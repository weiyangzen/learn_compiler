# Research: sources/rust/library/core/src/ops/function.rs

## Purpose

`function.rs` defines Rust's callable trait family: `Fn`, `FnMut`, and `FnOnce`. These lang-item traits back closure calls, function-like generic bounds, and the `extern "rust-call"` tuple ABI used by call operator lowering.

## Important APIs/Data Structures

- `Fn<Args>`: immutable repeated call trait extending `FnMut`, with `call(&self, Args)`.
- `FnMut<Args>`: mutable repeated call trait extending `FnOnce`, with `call_mut(&mut self, Args)`.
- `FnOnce<Args>`: consuming call trait with associated `Output` and `call_once(self, Args)`.
- Reference impls: `&F` implements all three when `F: Fn`; `&mut F` implements `FnMut` and `FnOnce` when `F: FnMut`.
- `Args: Tuple` and `extern "rust-call"` define how argument lists are passed as tuples.

## Control Flow

The trait hierarchy encodes call capability. A callable that can be invoked immutably can also be used where mutable or once-only invocation is sufficient. A callable that needs mutable access can still be consumed for one call. Reference impls forward calls to the underlying callable while preserving these capabilities: shared references only forward to `Fn`, and mutable references forward to `FnMut`.

The actual call syntax `f(a, b)` is compiler-lowered to the appropriate call trait method after closure kind analysis and autoderef/autoref. Associated `Output` on `FnOnce` is shared by the supertrait hierarchy.

## Dependencies

The file depends on `crate::marker::Tuple`, compiler lang items for the call traits and output type, `rust-call` ABI support, closure kind inference, const trait infrastructure, and diagnostic messages for failed callable bounds.

## Integration Points

`ops::mod.rs` reexports the three traits as stable API. The prelude and generic library APIs use them heavily for callbacks, iterators, futures, and adapters. The compiler implements these traits automatically for closures and function pointers and uses the lang items for call expression type checking.

## Risks

The hierarchy is foundational: incorrect blanket impls would change which closures satisfy generic bounds and could permit mutation or moves through the wrong receiver form. The `extern "rust-call"` ABI and `Tuple` bound are compiler-facing details, so changes require tight coordination with call lowering. Diagnostics are also high visibility because callable-bound failures are common.

## Test/Build Signals

Signals include closure kind tests for immutable, mutable, and consuming captures; generic bound tests for each trait; function pointer callable tests; const trait implementation tests; and UI tests for unsafe function and zero-argument callable diagnostics. Build signals include lang-item collection and `fn_traits` feature-gate behavior for direct method calls.
