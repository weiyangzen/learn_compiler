# Research: sources/rust/compiler/rustc_thread_pool/src/compile_fail/rc_return.rs

## Purpose
Provides compile-fail doctests proving `join` return values must satisfy `Send`, rejecting `Rc` returned from either closure.

## Important APIs/Data Structures
The snippets import `std::rc::Rc` and call `rustc_thread_pool::join`. One snippet returns `Rc::new(22)` from the left closure; the other returns `Rc::new(23)` from the right closure.

## Control Flow
There is no runtime path. Type checking must reject each `join` invocation because `Rc<T>` is not `Send` and `join` may move closure results between threads.

## Dependencies
Depends on the `RA: Send` and `RB: Send` bounds in `join`, plus Rust's `Rc` non-`Send` semantics. Expected error is `E0277`.

## Integration Points
Included through the compile-fail module. It verifies the public `join` API keeps non-thread-safe return values from crossing thread boundaries.

## Risks
If bounds on `join` are relaxed accidentally, these snippets could compile and expose unsound cross-thread movement. Error-code brittleness is the main maintenance risk.

## Test/Build Signals
Rustdoc compile-fail tests should fail both snippets with `E0277`.
