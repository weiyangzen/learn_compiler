# Research: sources/rust/library/core/src/task/ready.rs

## Purpose

`ready.rs` defines the `ready!` macro, a convenience macro for poll-based code. It extracts the value from `Poll::Ready(t)` and returns `Poll::Pending` early from the enclosing function when the expression is pending.

The macro removes repetitive match boilerplate in manual `Future::poll` implementations and similar poll-returning functions.

## Important APIs/Data Structures

- `pub macro ready($e:expr)` is the only item in this file.
- The macro expands to a `match` on `$crate::task::Poll`:
  - `Poll::Ready(t) => t`
  - `Poll::Pending => return Poll::Pending`
- It is stable under `ready_macro` since Rust 1.64.
- `#[rustc_macro_transparency = "semiopaque"]` controls compiler handling of macro hygiene/transparency.

## Control Flow

At expansion sites, the macro evaluates the supplied expression exactly as the match scrutinee. If the expression is ready, the contained value becomes the macro result. If it is pending, control exits the current function immediately with `Poll::Pending`.

Because the pending arm uses `return`, the surrounding function must be compatible with returning `Poll<_>`. This design intentionally bakes in pending propagation rather than exposing an intermediate control-flow value.

## Dependencies

- `$crate::task::Poll` is referenced hygienically so the macro works from both `core` and reexported contexts.
- Typical use depends on `core::future::Future`, `core::task::Context`, and `core::pin::Pin`, as shown by the doctest.
- `task/mod.rs` reexports the macro as `core::task::ready`.

## Integration Points

- Manual `Future::poll` implementations use `ready!(sub_future.poll(cx))` to pause until subcomponents are complete.
- Stream-like or sink-like poll APIs can use the same macro whenever their pending path returns `Poll::Pending`.
- The macro is part of the public `core::task` and `std::task` ergonomics surface.

## Risks

- The early `return` means the macro is only valid in functions whose return type can accept `Poll::Pending`; using it in incompatible contexts causes compile errors.
- Since `$e` is evaluated in a match scrutinee, expression side effects occur before any early return.
- Any change to the macro path must preserve hygiene through `$crate` so reexports keep working.
- The macro intentionally does not handle `Result` or `Option`; callers needing error propagation must combine it with other control-flow constructs.

## Test/Build Signals

- Rustdoc examples demonstrate direct use in a poll function and show the equivalent expanded match.
- Macro hygiene tests should verify use through `std::task::ready` and `core::task::ready` still expands to the correct `$crate::task::Poll` path.
- Compile-fail coverage should include incompatible return contexts if macro diagnostics are important.
- Async manual-poll tests should confirm `Pending` is returned without executing code after the macro call.
