# Research: sources/valgrind/coregrind/pub_core_extension.h

## Purpose
Declares extension instruction handling for client execution.

## Important APIs/Data Structures
Defines `enum ExtensionError` with `ExtErr_OK` and `ExtErr_Illop`, and exports `VG_(client_extension)(ThreadId tid)`.

## Control Flow
When the core detects a client extension operation, it calls `client_extension` for the current thread and handles either success or illegal operation.

## Dependencies
Includes `pub_core_basics.h`.

## Integration Points
Integrates with instruction decoding/dispatch paths that need to emulate or reject extension operations.

## Risks
The API is intentionally narrow; unsupported operations must be reported as illegal without corrupting thread state.

## Test/Build Signals
Build confirms the enum and entry point. Runtime tests should exercise supported extension operations and illegal-operation signaling.
