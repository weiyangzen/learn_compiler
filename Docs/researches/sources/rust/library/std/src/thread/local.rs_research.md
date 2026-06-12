# Research: sources/rust/library/std/src/thread/local.rs

## Purpose
This file defines the public `thread_local!` macro, `LocalKey<T>`, access error type, and convenience methods for thread-local `Cell` and `RefCell` values.

## Important APIs/Data Structures
`LocalKey<T>` stores an `inner` thunk returning a pointer to the current thread's value. `thread_local_process_attrs!` parses attributes and separates `rustc_align_static` from other attributes before delegating to backend `thread_local_inner!`. `AccessError` represents access during or after destruction. Specialized impls provide `Cell` methods (`set`, `get`, `take`, `replace`, unstable `update`) and `RefCell` methods (`with_borrow`, `with_borrow_mut`, `set`, `take`, `replace`).

## Control Flow
The exported `thread_local!` macro delegates to `thread_local_process_attrs!`, which emits public or private `const LocalKey` items. `LocalKey::with()` calls `try_with()` and panics on `AccessError`. `try_with()` invokes the backend thunk and turns a null pointer into `AccessError`. `initialize_with()` supports direct initialization by helper setters, bypassing the lazy initializer if possible.

## Dependencies
It depends on `Cell`, `RefCell`, `Error`, `fmt`, and `thread::local_impl` re-exports from `sys::thread_local`.

## Integration Points
All user-facing `thread_local!` declarations flow through this file and into backend-specific storage. `spawnhook.rs` uses `thread_local!` to maintain per-thread spawn hook lists.

## Risks
The thunk returns a pointer whose apparent `'static` lifetime is only valid for the current thread and before destruction. Macro hygiene and attribute handling are delicate, especially nested `cfg_attr`. Reentrant initialization and destructor-time access produce backend-dependent panics, aborts, or `AccessError`.

## Test/Build Signals
Thread-local macro tests, shadowing tests, alignment tests, `Cell`/`RefCell` helper tests, and platform TLS destructor tests are the main signals. This file itself has no local unit tests.
