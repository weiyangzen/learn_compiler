# Research: sources/valgrind/coregrind/m_extension/priv_extension.h

## Purpose

`priv_extension.h` is the private extension-module interface between Valgrind core code and architecture-specific extension handlers. It declares the single extension dispatch entry point used by the core to emulate or execute client extension operations that are not handled through ordinary VEX translation.

## Important APIs/Data Structures

- `enum ExtensionError ML_(do_client_extension)(ThreadState* thread_state)` is the exported private entry point implemented by the architecture-specific extension file.
- The declaration uses `ThreadState` so the implementation can inspect and modify guest registers, condition-code state, and memory-tracking metadata.
- The return type `enum ExtensionError` comes from the public core extension interface and reports success or illegal/unsupported operations.

## Control Flow

This header has no runtime control flow. Compilation units include it to obtain the architecture-specific dispatcher prototype, then call `ML_(do_client_extension)` with the current thread state when the client requests an extension operation.

## Dependencies

- `pub_core_extension.h` supplies `enum ExtensionError` and extension IDs.
- `pub_core_threadstate.h` supplies `ThreadState`.
- The `ML_` namespace macro ties the symbol to Valgrind's module-local naming convention.

## Integration Points

The primary implementation for this work item is `extension-s390x.c`, where the dispatcher decodes the extension ID and invokes PRNO, NNPA, DFLTCC, STFLE, and crypto handlers. Core syscall/extension paths include this header rather than knowing each architecture handler directly.

## Risks

The interface is intentionally narrow, so ABI or signature drift would break every extension implementation. Because the implementation receives a mutable `ThreadState`, incorrect handler code can corrupt guest registers, condition-code state, or tool shadow-state tracking.

## Test/Build Signals

Build coverage should compile the extension module for architectures that provide an implementation. Runtime signals are successful dispatch of supported extension IDs and correct `ExtensionError` propagation for illegal client operations.
