Now that we have a basic understanding of how [suspension](https://github.com/HaxeFoundation/hxcoro/wiki/Suspension) works, we can talk about cancellation. Let us first verify that cancellation indeed seems to be doing what we intuitively expect it to do:

```haxe
import hxcoro.dispatchers.TrampolineDispatcher;
import hxcoro.schedulers.VirtualTimeScheduler;
import hxcoro.Coro.*;
import hxcoro.CoroRun;

using hxcoro.run.ContextRun;

function main() {
	final scheduler = new VirtualTimeScheduler();
	final task = CoroRun.with(new TrampolineDispatcher(scheduler)).createTask(_ -> {
		trace("Task has started");
		delay(100000);
		trace("Task has finished");
	});
	task.start();
	var stepCounter = 0;
	while (task.isActive()) {
		++stepCounter;
		if (stepCounter == 100) {
			trace("task.cancel()");
			task.cancel();
		}
		scheduler.advanceBy(1);
	}
	trace('Done after $stepCounter steps');
}
```

Running this outputs:

<!-- test: output -->
```
source/Main.hx:11: Task has started
source/Main.hx:20: task.cancel()
source/Main.hx:25: Done after 100 steps
```

If we delete the entire `if`-block around the `task.cancel()` call, we get this output instead:

```
source/Main.hx:11: Task has started
source/Main.hx:13: Task has finished
source/Main.hx:21: Done after 100000 steps
```

So far so good, there shouldn't be any surprises here. However, there is indeed a certain complexity behind this if we start to look behind the curtains and try to understand how it actually works. That complexity already starts with the name: it is technically not accurate to name the function `cancel` - a more apt name would be `requestCancellation`.

This is because cancellation in hxcoro is _cooperative_, which means that we nicely ask a task to cancel itself instead of forcefully shutting it down like, for instance, a thread. We can think of it as setting a flag to `true`, which is checked by the internal mechanism at the appropriate places so it can react to it. The following program is somewhat similar to what actually happens:

```haxe
import hxcoro.dispatchers.TrampolineDispatcher;
import hxcoro.schedulers.VirtualTimeScheduler;
import hxcoro.Coro.*;
import hxcoro.CoroRun;

using hxcoro.run.ContextRun;

function main() {
	final scheduler = new VirtualTimeScheduler();
	var cancellationRequested = false;
	final task = CoroRun.with(new TrampolineDispatcher(scheduler)).createTask(_ -> {
		trace("Task has started");
		while (!cancellationRequested) {
			delay(1);
		}
		trace("Task has finished");
	});
	task.start();
	var stepCounter = 0;
	while (task.isActive()) {
		++stepCounter;
		if (stepCounter == 100) {
			trace("cancellationRequested = true");
			cancellationRequested = true;
		}
		scheduler.advanceBy(1);
	}
	trace('Done after $stepCounter steps');
}
```

The output:

<!-- test: output -->
```
source/Main.hx:12: Task has started
source/Main.hx:23: cancellationRequested = true
source/Main.hx:16: Task has finished
source/Main.hx:28: Done after 100 steps
```

The question then is where that flag is stored, and who checks it.

## Cancellation tokens

Tasks in hxcoro implement the `ICancellationToken` interface, which requires a `cancellationException` field to exist on its implementation classes. Instead of a boolean flag, we detect a cancellation request by checking `cancellationException != null`. This is accessed via the context, using `haxe.coro.cancellation.CancellationToken` as a key. We can make the value visible in our initial example:

```haxe
import haxe.coro.cancellation.CancellationToken;
import haxe.exceptions.CancellationException;
import hxcoro.dispatchers.TrampolineDispatcher;
import hxcoro.schedulers.VirtualTimeScheduler;
import hxcoro.Coro.*;
import hxcoro.CoroRun;

using hxcoro.run.ContextRun;

function main() {
	final scheduler = new VirtualTimeScheduler();
	final task = CoroRun.with(new TrampolineDispatcher(scheduler)).createTask(node -> {
		try {
			trace(node.context.get(CancellationToken).cancellationException); // null
			delay(100000);
		} catch(exc:CancellationException) {
			trace(node.context.get(CancellationToken).cancellationException); // Cancellation
		}
	});
	task.start();
	var stepCounter = 0;
	while (task.isActive()) {
		++stepCounter;
		if (stepCounter == 100) {
			trace("task.cancel()");
			task.cancel();
		}
		scheduler.advanceBy(1);
	}
}
```

Basically, a call to `task.cancel()` will cause `cancellationException` to have a non-null value, and that then means that we're supposed to cancel. The last open question is then where this is actually checked. First, we can confirm that it's not checked for any and all suspensions by creating our task to simply suspend without calling its continuation:

```haxe
	final task = CoroRun.with(new TrampolineDispatcher(scheduler)).createTask(_ -> {
		suspend(_ -> {});
	});
```

This will cause the program to hang even though `task.cancel()` is called, because our task does simply not cooperate. Fortunately, it is easy enough to make it cooperate:

```haxe
	final task = CoroRun.with(new TrampolineDispatcher(scheduler)).createTask(_ -> {
		suspendCancellable(_ -> null);
	});
```

`suspendCancellable` is a version of `suspend` that supports cancellation. The function we pass to it can return a callback that is invoked upon cancellation, which allows cleaning up any resources. We don't need that here, so we return `null`. In fact, `suspendCancellable` is what several other hxcoro functions use when suspending, such as `yield` and `delay`. This is why our initial example with the `delay(100000)` supported cancellation. In general, hxcoro supports cancellation for all its suspension points.

As a final remark, there is something else that's interesting about this delay-case in particular: as we can see when executing the code, we do not wait for the delay to finish and then cancel; instead we cancel it immediately. This demonstrates that hxcoro provides a *prompt cancellation guarantee*, which really just means that cancellation happens as early as possible.