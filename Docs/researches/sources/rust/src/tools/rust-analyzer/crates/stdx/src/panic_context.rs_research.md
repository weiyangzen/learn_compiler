# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/panic_context.rs

## Purpose
This file augments panic output with thread-local contextual frames. It lets callers enter scoped context that is printed before the default panic hook.

## Important APIs and Data Structures
`PanicContext` is an RAII guard that pops one frame on drop. `enter(frame)` installs the panic hook once and pushes a frame. `with_ctx` accesses the thread-local vector of frames.

## Control Flow
The first `enter` installs a hook that prints all active frames and then calls the previous hook. Every `enter` pushes a frame; dropping the guard pops it. Frames are thread-local, so unrelated threads have separate panic context stacks.

## Dependencies
It depends on `std::panic`, `std::sync::Once`, and thread-local `RefCell<Vec<String>>`.

## Integration Points
Long-running analysis or test code can wrap operations with context so panics include the current file, query, or operation.

## Risks
Drop asserts that a frame exists, so leaking or out-of-order manipulation would panic during cleanup. The hook prints to stderr during panic, which is appropriate but not structured.

## Test/Build Signals
There are no local tests. Validation requires inducing panics under nested contexts and confirming context output plus default hook behavior.
