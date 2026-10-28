Calling a coroutine requires passing an instance of `haxe.coro.IContinuation` as the first argument. Within coroutine world, this is handled by the compiler automatically and rarely surfaces to users. However, it can be instructive to inspect this. First, we can verify that we indeed need a continuation instance:

<!-- test: error="Not enough arguments" -->
```haxe
function main() {
	@:coroutine function f() {}
	f(); // Not enough arguments, expected _hx_continuation:haxe.coro.IContinuation<Any>
}
```

The Haxe standard library comes with `haxe.coro.continuations.FunctionContinuation`, which simply forwards to a callback function. For the sake of learning, let us implement the `IContinuation` interface in a custom class instead:

<!-- test: prelude -->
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
	f(cont, 0); // the continuation then traces: null, null
}
```

We also use this example to demonstrate that the continuation is the _leading_ argument. This makes supporting features like optional arguments much simpler.

Note that our continuation is resumed even though we never call `resume` ourselves. Resuming the continuation is how a coroutine reports its result to its caller, which we look at in more detail below. Since `f` doesn't return anything, the result is `null`.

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
		fib(cont, i); // traces 0, 1, 1, 2, 3, 5, 8, 13, 21, 34
	}
}
```

## Suspension result

Internally, any call to a coroutine returns an instance of `haxe.coro.SuspensionResult`, which tells the caller how the call went. Its `state` field is one of three possible values:

* `Returned`: The call returned a value normally. That value is available in the `result` field.
* `Thrown`: The call caused an exception. The exception is available in the `error` field.
* `Pending`: The function is still executing asynchronously. This is where we typically interact with the dispatcher.

Within coroutine world, the compiler inspects this value automatically. When we call a coroutine from normal code, as in our examples above, the compiler instead turns `f(cont)` into `f(cont).resolveTo(cont)`, so the call itself has no value. `resolveTo` resumes our continuation immediately if the call returned or threw, and does nothing if it is pending:

```haxe
function main() {
	@:coroutine function f() {
		return "foo";
	}
	@:coroutine function g():String {
		throw "bar";
	}
	final cont = new MyContinuation(Context.create());
	f(cont); // foo, null
	g(cont); // null, bar
}
```

Note how the exception thrown by `g` doesn't escape the call. Instead, it is passed to our continuation as an error.

In the `Pending` case, the continuation is resumed later by whoever resumes the suspended coroutine. We can observe this by suspending and storing the continuation of the suspension point, which we will learn more about when discussing [suspension](https://github.com/HaxeFoundation/hxcoro/wiki/Suspension):

```haxe
import hxcoro.Coro.*;

function main() {
	var stored:Null<IContinuation<String>> = null;
	@:coroutine function waitForValue():String {
		return suspend(cont -> stored = cont);
	}
	final cont = new MyContinuation(Context.create());
	waitForValue(cont);
	trace("waitForValue returned");
	stored.resume("hello", null);
}
```

This outputs `waitForValue returned` first, and only then does our continuation trace `hello, null`: the call to `waitForValue` returned while the coroutine was still pending, and our continuation was only resumed once we called `stored.resume`.

This is, in essence, what hxcoro tasks do as well: a task is the continuation of the coroutine it executes, and it completes once that continuation is resumed.