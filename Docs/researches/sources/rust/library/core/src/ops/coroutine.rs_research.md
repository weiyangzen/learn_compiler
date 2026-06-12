# Research: sources/rust/library/core/src/ops/coroutine.rs

## Purpose

`coroutine.rs` defines the unstable coroutine trait interface exposed by `core::ops`. It models compiler-generated coroutine values that can be resumed, yield intermediate values, and eventually complete with a return value.

## Important APIs/Data Structures

- `CoroutineState<Y, R>` with `Yielded(Y)` and `Complete(R)`.
- `Coroutine<R = ()>` lang-item trait with associated `Yield` and `Return` types.
- `Coroutine::resume(self: Pin<&mut Self>, arg: R)` returning `CoroutineState`.
- Forwarding impl for `Pin<&mut G>` where `G: Coroutine<R>`.
- Forwarding impl for `&mut G` where `G: Coroutine<R> + Unpin`.

## Control Flow

Calling `resume` starts or continues the coroutine until the next suspension or final return. A suspension returns `CoroutineState::Yielded(y)` and leaves the coroutine resumable. Completion returns `CoroutineState::Complete(r)`, after which resuming is documented as a programmer error and compiler-generated coroutines panic on repeated resume.

The forwarding impl for `Pin<&mut G>` resumes the underlying pinned coroutine through `as_mut`. The impl for `&mut G` is restricted to `Unpin`, allowing `Pin::new(&mut *self)` before forwarding. This preserves pinning requirements while making common receiver wrappers usable.

## Dependencies

The file depends on `crate::pin::Pin` and the compiler's coroutine lang items. It also relies on `Unpin` from the prelude/core environment and on compiler-generated coroutine types implementing the trait.

## Integration Points

The trait is the low-level substrate for compiler coroutine lowering and, indirectly, async/await machinery. `ops::mod.rs` reexports `Coroutine` and `CoroutineState` behind `coroutine_trait`. The `Pin` API is the primary safety boundary because coroutine state machines may contain self-references after suspension.

## Risks

The main soundness risk is movement after suspension. Any impl or wrapper that bypasses `Pin` invariants can invalidate references held inside the coroutine state machine. Another risk is semantic mismatch between the documented repeated-resume behavior and custom trait impls, since the trait cannot force all implementations to panic after completion. Stability is also sensitive because coroutine syntax and trait shape are still unstable.

## Test/Build Signals

Useful signals include UI and run-pass tests for coroutine literals, yielding, completion, repeated resume behavior, pinned receiver forwarding, and `Unpin`-gated `&mut` forwarding. Build signals include lang-item resolution, feature-gate checks for `coroutines` and `coroutine_trait`, and rustdoc coverage for the unstable API.
