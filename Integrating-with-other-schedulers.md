Coroutines in Haxe and, by extension, hxcoro are designed in a way that scheduling is not strictly tied to a specific scheduler. While we aim to provide a very efficient scheduler in hxcoro, one could use a different mechanism entirely. On this page we give an example of how to integrate with `haxe.EventLoop` in two different ways:

1. By creating an adapter scheduler that interacts with `EventLoop`.
2. By running hxcoro's `RealTimeScheduler` as part of an event in `EventLoop`.

## Dispatchers and schedulers

Asynchronous execution is managed by two parts that work together:

* A *dispatcher* extends the abstract class `haxe.coro.dispatchers.Dispatcher` and decides where and when code is executed via its `dispatch` function. It is the dispatcher that is stored in the coroutine context.
* A *scheduler* implements the interface `haxe.coro.schedulers.IScheduler` and is responsible for anything related to time. Each dispatcher has a scheduler, which is available through its `scheduler` field.

This means that we can integrate with a different mechanism by implementing only a scheduler and combining it with one of the dispatchers that come with hxcoro.

## EventLoopSchedulerAdapter

`IScheduler` requires two functions: `schedule` resumes a continuation after a given number of milliseconds and returns a handle that allows cancelling this, and `now` returns the current time. Here's an example implementation on top of `haxe.EventLoop`:

<!-- test: module=EventLoopSchedulerAdapter -->
```haxe
// EventLoopSchedulerAdapter.hx
import haxe.EventLoop;
import haxe.Int64;
import haxe.Timer;
import haxe.coro.IContinuation;
import haxe.coro.dispatchers.Dispatcher;
import haxe.coro.dispatchers.IDispatchObject;
import haxe.coro.schedulers.IScheduler;
import haxe.coro.schedulers.ISchedulerHandle;

class EventLoopSchedulerHandle implements ISchedulerHandle implements IDispatchObject {
	final event:Event;
	final cont:IContinuation<Any>;
	var closed = false;

	public function new(event:Event, cont:IContinuation<Any>) {
		this.event = event;
		this.cont = cont;
	}

	public function run() {
		event.stop();
		if (!closed) {
			cont.context.getOrRaise(Dispatcher).dispatch(this);
		}
	}

	public function onDispatch() {
		cont.resume(null, null);
	}

	public function close() {
		closed = true;
		event.stop();
	}
}

class EventLoopSchedulerAdapter implements IScheduler {
	final eventLoop:EventLoop;

	public function new(eventLoop:EventLoop) {
		this.eventLoop = eventLoop;
	}

	public function schedule(ms:Int64, cont:IContinuation<Any>):ISchedulerHandle {
		final event = eventLoop.addAsync();
		event.delay(Int64.toInt(ms) / 1000); // don't do this at home
		final handle = new EventLoopSchedulerHandle(event, cont);
		event.start(handle.run);
		return handle;
	}

	public function now() {
		return Timer.milliseconds();
	}
}
```

Note that the event callback does not resume the continuation directly. Instead, it hands the handle to the dispatcher of the continuation's context, which then calls `onDispatch`. Schedulers should generally do this because resuming a continuation directly could execute arbitrary amounts of code in the scheduler callback, and on a thread that the dispatcher doesn't expect.

With this, we can write our own `runCoro` function that executes a coroutine using this scheduler:

<!-- test: id=nonblocking -->
```haxe
import haxe.EventLoop;
import hxcoro.CoroRun;
import hxcoro.Coro.*;
import hxcoro.dispatchers.TrampolineDispatcher;
import hxcoro.task.NodeLambda;

using hxcoro.run.ContextRun;

function runCoro<T>(lambda:NodeLambda<T>) {
	final scheduler = new EventLoopSchedulerAdapter(EventLoop.current);
	final context = CoroRun.with(new TrampolineDispatcher(scheduler));
	context.launchTask(lambda);
}

function main() {
	runCoro(node -> {
		trace("It");
		delay(500);
		trace("worked!");
	});
}
```

We combine our scheduler with hxcoro's `TrampolineDispatcher`, which executes code on the current thread, and start a task in that context using `launchTask` from `hxcoro.run.ContextRun`. After `main` returns, the Haxe entry point runs the main event loop, which executes our events and keeps the program running until all of them are done.

Given the nature of `haxe.EventLoop`, this is unlikely to be very efficient, but a different loop implementation might utilize a similar strategy.

## Attaching to `haxe.EventLoop`

As an alternative, we can use hxcoro's `RealTimeScheduler` and run it as a recurring event of `haxe.EventLoop` like so:

```haxe
import haxe.EventLoop;
import hxcoro.CoroRun;
import hxcoro.Coro.*;
import hxcoro.dispatchers.TrampolineDispatcher;
import hxcoro.schedulers.RealTimeScheduler;
import hxcoro.task.NodeLambda;

using hxcoro.run.ContextRun;

final scheduler = new RealTimeScheduler();
final context = CoroRun.with(new TrampolineDispatcher(scheduler));
var activeTasks = 0;
var event:Null<Event> = null;

function runCoro<T>(lambda:NodeLambda<T>) {
	if (activeTasks++ == 0) {
		event = EventLoop.current.add(() -> scheduler.loop(NoWait));
	}
	final task = context.launchTask(lambda);
	task.onCompletion((_, _) -> {
		if (--activeTasks == 0) {
			event.stop();
		}
	});
}

function main() {
	runCoro(node -> {
		trace("It");
		delay(500);
		trace("worked!");
	});
}
```

The idea is to let the scheduler process its events on each iteration of the real event loop by calling `scheduler.loop(NoWait)`, which executes everything that is due without waiting. We count the active tasks so that we can stop our event once all of them have completed, and add it again if `runCoro` is called afterwards.

Since our event runs on every iteration of the event loop, this effectively polls the scheduler and keeps the CPU busy while we wait for delays to pass.

## Blocking vs. non-blocking

It should be noted that in both approaches above, the call to `runCoro` is non-blocking. We can verify this by calling it twice:

<!-- test: id=twice patch=nonblocking -->
```haxe
function main() {
	runCoro(node -> {
		trace("It");
		delay(500);
		trace("worked!");
	});
	runCoro(node -> {
		trace("It");
		delay(500);
		trace("worked!");
	});
}
```

Running this outputs:

<!-- test: output=nopos -->
```
It
It
worked!
worked!
```

If a blocking behavior is desired, we need to drive the real event loop forward ourselves until our task completes. For our first approach, `runCoro` then looks like this:

<!-- test: id=blocking patch=twice -->
```haxe
function runCoro<T>(lambda:NodeLambda<T>):T {
	final scheduler = new EventLoopSchedulerAdapter(EventLoop.current);
	final context = CoroRun.with(new TrampolineDispatcher(scheduler));
	final task = context.launchTask(lambda);
	while (task.isActive()) {
		EventLoop.current.loopOnce();
	}
	switch (task.getError()) {
		case null:
			return task.get();
		case error:
			throw error;
	}
}
```

The output is then as one would expect:

<!-- test: output=nopos -->
```
It
worked!
It
worked!
```

A blocking run function also allows us to return values:

<!-- test: patch=blocking -->
```haxe
function main() {
	final value = runCoro(node -> {
		trace("It");
		delay(500);
		trace("worked!");
		return "value";
	});
	trace(value); // value
}
```

And catch exceptions:

<!-- test: patch=blocking -->
```haxe
function main() {
	try {
		runCoro(node -> {
			trace("It");
			delay(500);
			trace("worked!");
			throw "exc";
		});
	} catch (e:String) {
		trace(e); // exc
	}
}
```