# Research: sources/uclibc-ng/include/spawn.h

## Purpose

`spawn.h` exposes the POSIX process-spawn API and uClibc-ng inline helpers for spawn attributes and file action objects.

## Important APIs and Data Structures

Key structures are `posix_spawnattr_t and posix_spawn_file_actions_t. APIs include posix_spawn`, `posix_spawnp`, `inline attribute init/destroy/get/set functions for signal defaults/mask`, `flags`, `process group`, `scheduling policy/parameters`, `file action init/destroy`, `and external add-open/add-close/add-dup2 functions. Flags include reset IDs`, `process group`, `signal default/mask`, `scheduler settings`, `and GNU POSIX_SPAWN_USEVFORK`.

## Control Flow

Runtime flow creates a child process, applies file actions and attributes, then executes the target path or `PATH`-searched file. Several helper routines are inline setters/getters; invalid flags and invalid scheduler policies return `EINVAL` immediately.

## Dependencies

Dependencies include `<features.h>`, `<sched.h>`, `<signal.h>`, `<sys/types.h>`, `<errno.h>`, `<string.h>`, `and <stdlib.h>`.

## Integration Points

It integrates with shells, supervisors, posix_spawn-based process launchers, and libc internals that implement spawn without forcing every caller to use `fork` directly.

## Risks

Risks include inline ABI coupling to private structure fields, ownership of dynamically allocated file actions, feature-gated `USEVFORK`, and scheduler policy validation limited to known constants.

## Test and Build Signals

Signals include compile tests for spawn launchers, unit tests for inline attr setters returning `EINVAL` on invalid input, and runtime spawn tests covering file action ordering.
