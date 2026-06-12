# Research: sources/uclibc-ng/librt/spawn.c

## Purpose

`spawn.c` implements `posix_spawn` and `posix_spawnp` using `vfork` or `fork`, spawn attributes, file actions, and `execve`.

## Important APIs/Data Structures

Important APIs are `posix_spawn`, `posix_spawnp`, internal `__spawni`, `execute_file_actions`, and `is_vfork_safe`. Key data structures are `posix_spawn_file_actions_t`, `posix_spawnattr_t`, and `struct __spawn_action` from `spawn_int.h`.

## Control Flow

`__spawni` chooses `vfork` for safe cases or requested `POSIX_SPAWN_USEVFORK`, otherwise `fork` on MMU targets. The child applies signal mask/defaults, scheduler, process group, IDs, file actions, then executes either a direct path or searches `PATH`. Failure in the child exits with status 127.

## Dependencies

It depends on signal, scheduler, process, fd, and exec syscalls; `not-cancel.h`; internal signal helpers; and `spawn_int.h` action tags.

## Integration Points

This is the central runtime for all spawn file-action helper files and the POSIX advanced realtime spawn API selected by `librt/Makefile.in`.

## Risks

The `vfork` path is sensitive to child-side operations before `execve`. Error reporting is limited to parent fork errors; child setup/exec failures become exit 127. PATH search error filtering must match POSIX expectations.

## Test/Build Signals

Tests should cover direct spawn, PATH search, file actions, signal masks/defaults, scheduler attributes, process groups, reset IDs, child failure exit 127, and no-MMU fork restrictions.
