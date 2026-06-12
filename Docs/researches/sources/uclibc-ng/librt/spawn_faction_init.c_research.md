# Research: sources/uclibc-ng/librt/spawn_faction_init.c

## Purpose

`spawn_faction_init.c` provides allocation support for POSIX spawn file-action arrays.

## Important APIs/Data Structures

Important APIs are `__posix_spawn_file_actions_realloc`, `posix_spawn_file_actions_init`, and `posix_spawn_file_actions_destroy` if present in this source. The key state is `__actions`, `__allocated`, and `__used` inside `posix_spawn_file_actions_t`.

## Control Flow

`__posix_spawn_file_actions_realloc` grows the action array by eight records with `realloc`, updates the pointer and capacity, and returns `ENOMEM` on allocation failure. Initialization/destruction paths prepare or release this array for the add-action helpers.

## Dependencies

It depends on `<spawn.h>`, `<stdlib.h>`, `<string.h>`, errno, and `spawn_int.h`.

## Integration Points

All `spawn_faction_add*.c` files use the realloc helper, and `spawn.c` later consumes the populated action array.

## Risks

Allocation state must remain consistent after `realloc` failure. Destroying while records still contain caller-owned paths does not own or free those paths.

## Test/Build Signals

Tests should initialize, grow beyond eight actions, destroy, and simulate allocation failure where possible.
