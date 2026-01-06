Coroutines in Haxe and, by extension, hxcoro are designed in a way that scheduling is not strictly tied to a specific scheduler. While we aim to provide a very efficient scheduler in hxcoro, one could use a different mechanism entirely. On this page we give an example of how to integrate with `haxe.EventLoop` in two different ways:

1. By creating an adapter scheduler that interacts with `EventLoop`.
2. By using our default `EventLoopScheduler` as part of an event in `EventLoop`.

## EventLoopSchedulerAdapter

Any coroutine scheduler has to extend `haxe.coro.schedulers.Scheduler` and provide implementations for its abstract methods. `Scheduler` is an abstract class instead of an interface because it has to return a specific value from its `getKey` function in order to be identified as a scheduler. Here's an example implementation on top of `haxe.EventLoop`:

```haxe
import haxe.coro.schedulers.Scheduler;
import haxe.coro.schedulers.ISchedulerHandle;
import haxe.coro.schedulers.IScheduleObject;
import haxe.EventLoop;
import haxe.Int64;
import haxe.Timer;

class EventSchedulerHandle implements ISchedulerHandle {
	final event:Event;

	public function new(event:Event) {
		this.event = event;
	}

	public function close() {
		event.stop();
	}
}

class EventLoopSchedulerAdapter extends Scheduler {
	final eventLoop:EventLoop;

	public function new(eventLoop:EventLoop) {
		super();
		this.eventLoop = eventLoop;
	}

	public function schedule(ms:Int64, func:() -> Void) {
		final event = if (ms == 0) {
			eventLoop.run(func);
		} else {
			final event = eventLoop.addAsync();
			event.delay(Int64.toInt(ms) / 1000); // don't do this at home
			event.start(() -> {
				event.stop();
				func();
			});
			event;
		}
		return new EventSchedulerHandle(event);
	}

	public function scheduleObject(obj:IScheduleObject) {
		eventLoop.run(() -> obj.onSchedule());
	}

	public function now() {
		return Timer.milliseconds();
	}
}
```

With this, we can write our own `runCoro` function that executes a coroutine using this scheduler:

```haxe
import sys.thread.Thread;
import hxcoro.CoroRun;
import hxcoro.task.NodeLambda;
import hxcoro.Coro.*;

var mainContext:Null<RunnableContext>;

function runCoro<T>(f:NodeLambda<T>) {
	if (mainContext == null) {
		final mainThread = Thread.current();
		final mainLoop = mainThread.events;
		final scheduler = new EventLoopSchedulerAdapter(mainLoop);
		mainContext = CoroRun.with(scheduler);
	}

	final task = mainContext.create(f);
	task.start();
}

function main() {
	runCoro(node -> {
		trace("It");
		delay(500);
		trace("worked!");
	});
}
```

Given the nature of `haxe.EventLoop`, this is unlikely to be very efficient, but a different loop implementation might utilize a similar strategy.

## Attaching to `haxe.EventLoop`

As an alternative, we can add hxcoro's `EventLoopScheduler` as a recurring event to `haxe.EventLoop` like so:

```haxe
import sys.thread.Thread;
import hxcoro.CoroRun;
import hxcoro.task.NodeLambda;
import hxcoro.Coro.*;
import hxcoro.schedulers.EventLoopScheduler;

var mainContext:Null<RunnableContext>;

function runCoro<T>(f:NodeLambda<T>) {
	if (mainContext == null) {
		final scheduler = new EventLoopScheduler();
		mainContext = CoroRun.with(scheduler);
		var event:haxe.EventLoop.Event = null;
		function runScheduler() {
			scheduler.run();
			if (!scheduler.hasEvents()) {
				event.stop();
				mainContext = null;
			}
		}
		final mainThread = Thread.current();
		final mainLoop = mainThread.events;
		event = mainLoop.add(runScheduler);
	}

	final task = mainContext.create(f);
	task.start();
}

function main() {
	runCoro(node -> {
		trace("It");
		delay(500);
		trace("worked!");
	});
}
```

The idea is to run `scheduler.run()` on each iteration of the real event loop, and then stop the event once all scheduler events have completed. We also set `mainContext = null` in order to allow a subsequent call to `runCoro` to create a new scheduler event.

## Blocking vs. non-blocking

It should be noted that in both approaches above, the call to `runCoro` is non-blocking. We can verify this by calling it twice:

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

```
It
It
worked!
worked!
```

If a blocking behavior is desired, we need to add something like this to the bottom of `runCoro`:

```haxe
	final mainLoop = Thread.current().events;
	while (task.isActive()) {
		mainLoop.loopOnce();
	}
	switch (task.getError()) {
		case null:
			return task.get();
		case error:
			throw error;
	}
```

That is, we have to drive the real event loop forward ourselves until our task completes. The output is then as one would expect:

```
It
worked!
It
worked!
```

A blocking run function also allows us to return values:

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