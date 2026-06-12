# Research: sources/rust/src/tools/miri/src/shims/unix/android/thread.rs

## Purpose
This file implements the Android `prctl` shim cases needed for thread names. It supports setting and getting the current thread name through Linux-compatible `PR_SET_NAME` and `PR_GET_NAME` operations.

## Important APIs/Data Structures
`TASK_COMM_LEN` is 16 bytes, matching Linux thread-name storage. The public `prctl` function validates a variadic C signature, decodes the operation code, reads required variadic arguments, and writes the result scalar to the destination.

## Control Flow
`prctl` checks that the first fixed argument is present, then matches op 15 or 16. For set-name, it reads the name pointer, gets the current pthread identity, and calls `pthread_setname_np` with truncation enabled. For get-name, it checks access to a 16-byte output buffer and calls `pthread_getname_np` without truncation. Unsupported operations throw unsupported.

## Dependencies
The module depends on shim signature helpers, `check_min_vararg_count`, shared Unix thread helpers, pointer access checking, and Miri scalar/layout APIs.

## Integration Points
Android foreign-item dispatch calls this for the `prctl` symbol. It reuses the generic Unix pthread name implementation so thread names remain consistent across supported Unix shims.

## Risks
Constants are hard-coded until libc exposes them in the expected version. Only thread-name operations are supported. Variadic argument validation only checks minimum count and then relies on scalar reads and pointer checks.

## Test/Build Signals
Tests should cover `PR_SET_NAME`, truncation to 16 bytes, `PR_GET_NAME`, invalid output buffers, missing variadic arguments, unsupported op values, and Android foreign dispatch integration.
