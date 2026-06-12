# Research: sources/uclibc-ng/librt/spawn_faction_addopen.c

## Purpose

`spawn_faction_addopen.c` appends a `posix_spawn_file_actions_addopen` file action record for later execution by `posix_spawn`.

## Important APIs/Data Structures

Important APIs/data structures are `posix_spawn_file_actions_addopen`, `posix_spawn_file_actions_t`, `struct __spawn_action`, action tag `spawn_do_open`, and fields `fd`, `path`, `oflag`, and `mode`.

## Control Flow

The function checks `fd` against `_SC_OPEN_MAX`, grows the action array with `__posix_spawn_file_actions_realloc` when full, writes the tagged action record, increments `__used`, and returns zero or an errno value.

## Dependencies

It depends on `<spawn.h>`, `<unistd.h>` for descriptor limits, errno values, and `spawn_int.h` for action layout.

## Integration Points

The record is consumed by `execute_file_actions` in `spawn.c` in the order actions were added.

## Risks

The stored open path is not copied, so callers must keep it valid until spawn execution. Descriptor-limit checks depend on `sysconf(_SC_OPEN_MAX)`.

## Test/Build Signals

Tests should add the action, inspect execution through `posix_spawn`, and verify invalid descriptors return `EBADF` and allocation failure returns `ENOMEM`.
