# Research: sources/rust-clippy/clippy_lints/src/types/rc_mutex.rs

## Purpose
Implements `RC_MUTEX`, warning on `Rc<Mutex<T>>` because `Rc` is single-threaded while `Mutex` is usually for shared threading.

## Important APIs/Data Structures
`check` receives the HIR type, path, and resolved outer `DefId`.

## Control Flow
The function requires the outer type to be diagnostic `Rc`, extracts the first generic type, confirms it is diagnostic `Mutex`, and emits help suggesting `Rc<RefCell<_>>` or `Arc<Mutex<_>>`.

## Dependencies
Uses `qpath_generic_tys`, `MaybeDef`, diagnostic item checks, and `span_lint_and_then`.

## Integration Points
Called from `types/mod.rs` under the non-body path type lint block.

## Risks
Generic constraints can force `Rc<Mutex<T>>`; the lint is restriction-level and cannot prove threading intent.

## Test/Build Signals
Test direct and nested `Rc<Mutex<_>>`, `Arc<Mutex<_>>`, `Rc<RefCell<_>>`, aliases, and exported API gating.
