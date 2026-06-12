# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/rc_mutex.rs

## Purpose
This helper reports `Rc<Mutex<T>>`, a suspicious combination of single-thread reference counting and multi-thread synchronization.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, qpath, def_id) -> bool`. It checks for outer `Rc` and first generic argument resolving to `Mutex`.

## Control Flow
If the current path is `Rc` and its first generic type is `Mutex`, the helper emits `RC_MUTEX` with help suggesting `Rc<RefCell<_>>` or `Arc<Mutex<_>>`.

## Dependencies
It uses diagnostic item resolution for `Rc` and `Mutex`, `qpath_generic_tys`, and Clippy diagnostics.

## Integration Points
The parent `Types` pass invokes this helper for path types when type-changing checks are enabled for the current context.

## Risks
Generic API constraints may require exactly `Rc<Mutex<T>>`, so this can be a false positive. The helper does not analyze thread usage or mutation patterns.

## Test/Build Signals
Tests should cover direct and imported `Rc<Mutex<_>>`, nested forms, `Arc<Mutex<_>>`, `Rc<RefCell<_>>`, and exported API suppression. Build risk is low.
