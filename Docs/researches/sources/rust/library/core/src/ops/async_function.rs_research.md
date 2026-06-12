# Research: sources/rust/library/core/src/ops/async_function.rs

## Purpose

`async_function.rs` defines the async-call trait family used by async closures and async functions that can be called through function-trait-like bounds. It mirrors `Fn`, `FnMut`, and `FnOnce`, but each call returns a `Future`, and repeated calls may return futures that borrow from the closure environment.

## Important APIs/Data Structures

- `AsyncFn<Args>`: immutable async call trait with `async_call(&self, Args)`.
- `AsyncFnMut<Args>`: mutable async call trait with associated `CallRefFuture<'a>` and `async_call_mut(&mut self, Args)`.
- `AsyncFnOnce<Args>`: by-value async call trait with associated `CallOnceFuture`, `Output`, and `async_call_once(self, Args)`.
- Reference impls for `&F` and `&mut F` forward to the underlying async callable.
- Internal lang-item helper `AsyncFnKindHelper<GoalKind>` projects coroutine-closure upvar layouts for compiler trait solving.

## Control Flow

The public trait hierarchy follows closure call capability: `AsyncFn` extends `AsyncFnMut`, and `AsyncFnMut` extends `AsyncFnOnce`. Immutable calls route through `async_call`, mutable calls through `async_call_mut`, and consuming calls through `async_call_once`. The reference impls preserve the same capability rules: `&F` implements all three async traits when `F: AsyncFn`, while `&mut F` implements `AsyncFnMut` and `AsyncFnOnce` when `F: AsyncFnMut`.

Associated future types encode whether the returned future can borrow from the closure. `CallRefFuture<'a>` is tied to the receiver borrow, while `CallOnceFuture` owns or otherwise captures enough state for a by-value call.

## Dependencies

The file depends only on `crate::future::Future` for associated future outputs and `crate::marker::Tuple` for the `extern "rust-call"` argument ABI. Compiler dependencies are represented through lang items, `#[rustc_paren_sugar]`, and the hidden async-closure helper trait.

## Integration Points

`ops::mod.rs` reexports these traits behind `async_fn_traits`. The compiler uses the lang items to lower async callable syntax, trait bounds, and coroutine closure capture handling. Generic library code can name these traits once the unstable public methods are available, while stable async closure syntax relies on the compiler-generated impls.

## Risks

The central risk is preserving the borrow relationship between call receivers and returned futures. A wrong associated future projection can permit futures to outlive captured references or reject valid async closures. The hidden helper trait is particularly sensitive because it couples closure kind inference, upvar analysis, and coroutine layout. The reference impls must also preserve `Fn`/`FnMut` capability distinctions; giving `&mut F` stronger capabilities than the underlying `F` would be unsound.

## Test/Build Signals

Useful signals include compiler tests for async closures implementing the expected async trait family, generic bounds over `AsyncFn*`, borrowed futures from repeated calls, mutable-capture async closures, and by-value async closures that move captures. Build coverage should include lang-item resolution, rustdoc rendering for the unstable methods, and const/stability gate checks for `async_fn_traits` and `async_closure`.
