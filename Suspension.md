When coming from a synchronous world, it can be difficult to grasp the concept of suspending functions. Let us begin by looking at a harmless example of how the control flow flows:

```haxe
import hxcoro.CoroRun;
import hxcoro.Coro.*;

function main() {
	CoroRun.run(_ -> {
		trace("1");
		suspend(cont -> {
			trace("2");
			cont.resume(null, null);
			trace("3");
		});
		trace("4");
	});
}
```

Running this produces the following output:

<!-- test: output -->
```
source/Main.hx:6: 1
source/Main.hx:8: 2
source/Main.hx:10: 3
source/Main.hx:12: 4
```

That's a good sign! This is the same that would happen if `suspend` simply called the function it receives and then returned, allowing the code below it to execute. However, only the first half of that is what actually happens: `suspend` does indeed call the function, but it doesn't simply return - it _suspends_ instead and control flow only continues if somebody calls `cont.resume`. We can confirm this by commenting out the call to `cont.resume(null, null)` and observing the new output:

```
source/Main.hx:6: 1
source/Main.hx:8: 2
source/Main.hx:10: 3
```

Also the program no longer terminates. This is because without a call to `cont.resume`, we never "return" from the `suspend` operation, which causes the task created by `CoroRun.run` to never finish executing its code, and then the blocking loop just waits forever.

In the general case, a call to `suspend` says this: execute the code below me only if someone resumes the continuation. We say "if" instead of "once" to avoid potential confusion with regards to when exactly the code below executes: as we can see in our initial example, we output `"3"` before `"4"` even though our call to `cont.resume(null, null)` happens before that. It is important to understand that a resume call does not behave like a direct callback; it's more appropriate to think of it in terms of "unlocking" the code and allowing it to run.

This behavior raises a specific question: if what we're currently executing is suspended, then who can resume our continuation? There are two main candidates for this, which we'll look at individually:

1. The scheduler
2. Another task

## Resuming via the scheduler

All coroutines and hxcoro tasks have access to a dispatcher, which is responsible for driving execution forward, and its scheduler, which is responsible for anything related to time. They can be accessed from the coroutine context like so:

```haxe
import haxe.coro.dispatchers.Dispatcher;
import hxcoro.CoroRun;
import hxcoro.Coro.*;

function main() {
	CoroRun.run(_ -> {
		suspend(cont -> {
			final dispatcher = cont.context.getOrRaise(Dispatcher);
			trace(dispatcher, dispatcher.scheduler);
			cont.resume(null, null);
		});
	});
}
```

The exact dispatcher and scheduler depend on the target. On the Haxe interpreter, this traces `hxcoro.dispatchers.ThreadPoolDispatcher,[ThreadAwareScheduler]`.

This is already enough to implement a simple delaying behavior:

```haxe
import haxe.coro.dispatchers.Dispatcher;
import hxcoro.CoroRun;
import hxcoro.Coro.*;

function main() {
	CoroRun.run(_ -> {
		trace("1");
		suspend(cont -> {
			cont.context.getOrRaise(Dispatcher).scheduler.schedule(1000 /* milliseconds */, cont);
		});
		trace("2");
	});
}
```

This outputs `"1"`, and then `"2"` a second later. The scheduler takes the continuation and resumes it once the given time has passed, using the dispatcher to do so. In essence, this is how `hxcoro.Coro.delay` works as well.

## Resuming from another task

In order to demonstrate this we first need a setup that supports running two tasks. This would be easy to do with structured concurrency, but in order to not confuse things, we shall do it manually here. Since any call to `CoroRun.run` is blocking, it is not the ideal tool for this job. We instead create two tasks in the same context like so:

```haxe
import hxcoro.run.Setup;

using hxcoro.run.ContextRun;

function main() {
	final setup = Setup.createTrampoline();
	final context = setup.createContext();
	final task1 = context.createTask(_ -> {
		trace("Task 1");
	});
	final task2 = context.createTask(_ -> {
		trace("Task 2");
	});
	task1.start();
	task2.start();
	while (task1.isActive() || task2.isActive()) {
		setup.loop.loop(Once);
	}
}
```

`Setup.createTrampoline()` creates a dispatcher that runs everything on the current thread, together with a scheduler that we have to drive forward ourselves by calling `setup.loop.loop(Once)` until our tasks are done.

Let us, for the sake of simplicity, just accept that both tasks run concurrently without worrying about the details too much. We can now let both tasks interact with each other:

```haxe
import hxcoro.run.Setup;
import hxcoro.Coro.*;

using hxcoro.run.ContextRun;

function main() {
	final setup = Setup.createTrampoline();
	final context = setup.createContext();
	var unresolvedContinuations = [];
	final task1 = context.createTask(_ -> {
		trace("Task 1 started");
		suspend(cont -> {
			unresolvedContinuations.push(cont);
		});
		trace("Task 1 stopping");
	});
	final task2 = context.createTask(_ -> {
		trace("Task 2 waiting for 1 second");
		delay(1000);
		for (cont in unresolvedContinuations) {
			cont.resume(null, null);
		}
		trace("Task 2 stopping");
	});
	task1.start();
	task2.start();
	while (task1.isActive() || task2.isActive()) {
		setup.loop.loop(Once);
	}
}
```

Running this outputs:

<!-- test: output -->
```
source/Main.hx:11: Task 1 started
source/Main.hx:18: Task 2 waiting for 1 second
source/Main.hx:23: Task 2 stopping
source/Main.hx:15: Task 1 stopping
```

Here's the order of operations:

1. Task 1 and task 2 start running.
2. Task 1 suspends and pushes the suspension continuation onto the `unresolvedContinuations` array.
3. Task 2 goes to sleep for one second.
4. Task 2 wakes up and iterates the `unresolvedContinuations` array to resume all continuations in there, which is the one from task 1.
5. Task 2 completes.
6. Task 1 resumes because the continuation was called.
7. Task 1 completes.

In closing, here's the equivalent code using structured concurrency as a little teaser:

```haxe
import hxcoro.CoroRun;
import hxcoro.Coro.*;

function main() {
	var unresolvedContinuations = [];
	CoroRun.run(node -> {
		node.async(node -> {
			trace("Task 1 started");
			suspend(cont -> {
				unresolvedContinuations.push(cont);
			});
			trace("Task 1 stopping");
		});

		node.async(node -> {
			trace("Task 2 waiting for 1 second");
			delay(1000);
			for (cont in unresolvedContinuations) {
				cont.resume(null, null);
			}
			trace("Task 2 stopping");
		});
	});
}
```