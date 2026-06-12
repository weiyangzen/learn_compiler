# Research: sources/newlib-cygwin/newlib/libc/posix/posix_spawn.c

## Purpose
`posix_spawn.c` implements `posix_spawn`, `posix_spawnp`, spawn file-action management, and spawn attribute management for Newlib.

## Important APIs/data structures
Public APIs include `posix_spawn`, `posix_spawnp`, file-action functions such as `posix_spawn_file_actions_init`, `destroy`, `addopen`, `adddup2`, `addclose`, optional `addchdir_np`/`addfchdir_np`, and attribute functions for init/destroy, flags, process group, scheduler, signal defaults, and signal masks. Internal helpers `process_spawnattr`, `process_file_actions_entry`, `process_file_actions`, and `do_posix_spawn` apply the requested changes. Private data structures are declared in `posix_spawn.h` and use `STAILQ` lists of action entries.

## Control flow
Spawn calls delegate to `do_posix_spawn`, which forks via Cygwin-specific helpers or `vfork`. In the child, it applies attributes, replays file actions in queue order, then executes either by exact path (`_execve`) or PATH search (`execvpe`). If setup or exec fails, the child exits 127 and communicates or leaves an error for the parent. File-action add functions allocate entries and append them to the queue; destroy walks the queue and frees path data. Attribute functions allocate, initialize, validate, set, or get fields.

## Dependencies
The source is excluded under `_NO_POSIX_SPAWN`. It includes signal, queue, wait, errno, fcntl, sched, spawn, stdlib, string, unistd, and private `posix_spawn.h`. It depends on process, exec, scheduler, user/group, signal, file descriptor, and optional chdir syscalls.

## Integration points
This file is included at ELIX level 4 and documented through `posix_spawn.def`. It bridges public `<spawn.h>` typedefs to Newlib's private structures and target process primitives. Cygwin has a special fork/exec synchronization path.

## Risks
The non-Cygwin path uses `vfork`, so child-side operations must be constrained and async-signal-safe enough for the target. Error propagation through a volatile variable after `vfork` is subtle and target-dependent. File-action memory ownership must be exact to avoid leaks. Attribute flag validation must stay aligned with `<spawn.h>` constants.

## Test/build signals
Tests should cover spawn by path and PATH search, explicit and inherited environments, open/dup2/close action ordering, optional chdir actions, signal mask/default attributes, process group, scheduler attributes where supported, reset IDs, error returns without child leaks, and destroy cleanup under allocation failures.
