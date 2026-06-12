# Research: sources/rust/compiler/rustc_thread_pool/src/compile_fail/rc_upvar.rs

## Purpose
Provides a compile-fail doctest proving closures passed to `join` cannot capture a shared `Rc`, because the closures must be `Send`.

## Important APIs/Data Structures
The snippet constructs `let r = Rc::new(22)` and calls `rustc_thread_pool::join(|| r.clone(), || r.clone())`.

## Control Flow
The attempted `join` requires both closures to capture `r`. Type checking rejects the closures because `Rc` is not safe to share or move across worker threads.

## Dependencies
Depends on `join` closure `Send` bounds and standard `Rc` auto-trait behavior. Expected error is `E0277`.

## Integration Points
Part of the crate doctest compile-fail suite. It protects the API boundary against non-thread-safe captures.

## Risks
The expected diagnostic may shift, but the semantic requirement should remain. If it compiled, `join` could permit non-`Send` shared state in parallel work.

## Test/Build Signals
Doctest success means the compiler reports `E0277` for the non-`Send` captured upvar.
