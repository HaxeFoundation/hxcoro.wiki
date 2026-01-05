Calling a coroutine requires passing an instance of `haxe.coro.IContinuation` as the first argument. Within coroutine world, this is handled by the compiler automatically and rarely surfaces to users. However, it can be instructive to inspect this. First, we can verify that we indeed need a continuation instance:

```haxe
function main() {
	@:coroutine function f() {}
	f(); // Not enough arguments, expected _hx_continuation:haxe.coro.IContinuation<Any>
}
```

The Haxe standard library does not come with a simple continuation class (`BaseContinuation` is not intended for this), but it is easy enough to implement the `IContinuation` interface in a custom class:

```haxe
import haxe.Exception;
import haxe.coro.context.Context;
import haxe.coro.IContinuation;

class MyContinuation<T> implements IContinuation<T> {
	public var context(get, null):Context;

	public function new(context:Context) {
		this.context = context;
	}

	public function get_context() {
		return context;
	}

	public function resume(result:T, error:Exception) {
		trace(result, error);
	}
}
```

This is enough to call a coroutine:

```haxe
function main() {
	@:coroutine function f(n:Int, a:Int = 0, b:Int = 1) {
		trace(n, a, b); // 0, 0, 1
	}
	final cont = new MyContinuation(Context.create());
	f(cont, 0);
}
```

We also use this example to demonstrate that the continuation is the _leading_ argument. This makes supporting features like optional arguments much simpler.

As we already mentioned, the compiler manages the continuation argument automatically once we're in the coroutine world. Any coroutine can just call another coroutine like a normal function. It can also call itself recursively:

```haxe
function main() {
	@:coroutine function fib(n:Int, a:Int = 0, b:Int = 1) {
		return switch (n) {
			case 0: a;
			case 1: b;
			case _: fib(n - 1, b, a + b);
		}
	}
	final cont = new MyContinuation(Context.create());
	for (i in 0...10) {
		trace(fib(cont, i).result);
	}
}
```

## Suspension result

In the previous example, we sneakily added the `.result` field access in order to access the returned value. Any call to a coroutine returns an instance of `haxe.coro.SuspensionResult`, which forces callers to inspect the nature of the result. As with continuation arguments, this is handled by the compiler automatically while we're in coroutine world, but on the boundary to our normal world, this data might become visible:

```haxe
function main() {
	@:coroutine function f() {
		return "foo";
	}
	final cont = new MyContinuation(Context.create());
	final result = f(cont);
	trace(result.state.toString(), result.result, result.error); // Returned, foo, null
}
```

The value of `result.state` indicates one of three possible states:

* `Returned`: The call returned a value normally. That value is available in the `result` field.
* `Thrown`: The call caused an exception. The exception is available in the `error` field.
* `Pending`: The function is still executing asynchronously. This is where we typically interact with the scheduler.

This gives us enough knowledge to write a simple function that accepts a coroutine, calls it with a continuation and inspects its suspension result:

```haxe
function runCoro<T>(coro:haxe.coro.Coroutine<() -> T>) {
	final cont = new MyContinuation(Context.create());
	final result = coro(cont);
	switch (result.state) {
		case Returned:
			cont.resume(result.result, null);
		case Thrown:
			cont.resume(null, result.error);
		case Pending:
			// need a scheduler for this
	}
}

function main() {
	runCoro(() -> return "foo");
	runCoro(() -> throw "foo");
}
```

This is, in essence, what hxcoro tasks do as well.