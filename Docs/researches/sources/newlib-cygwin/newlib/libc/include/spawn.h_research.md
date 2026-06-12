# Research: sources/newlib-cygwin/newlib/libc/include/spawn.h

## Purpose
This header declares POSIX spawn APIs for creating processes with file actions and spawn attributes.

## Important APIs/data structures
It declares opaque `posix_spawnattr_t` and `posix_spawn_file_actions_t` usage, spawn flags such as reset-IDs, process group, signal defaults/masks, scheduler, and file actions. APIs include `posix_spawn`, `posix_spawnp`, file-action add/destroy/init functions, and attribute get/set functions.

## Control flow
The API is declaration-only. Runtime behavior is configured through file-action and attribute objects passed to `posix_spawn` or `posix_spawnp`.

## Dependencies
It includes system types needed for `pid_t`, signal sets, scheduler parameters, and mode/file descriptor types through the header's own includes.

## Integration points
Process-launching code uses this as a structured alternative to `fork` plus `exec`. It integrates with signal, scheduler, and file-descriptor APIs.

## Risks
Spawn support may be partial on embedded targets. Attribute and file-action object layouts must remain opaque to callers and synchronized with the implementation.

## Test/build signals
Tests should compile all attribute and file-action operations, spawn a known executable, validate file descriptor actions, and verify signal/scheduler attributes where supported.
