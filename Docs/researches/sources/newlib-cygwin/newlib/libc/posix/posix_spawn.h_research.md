# Research: sources/newlib-cygwin/newlib/libc/posix/posix_spawn.h

## Purpose
`posix_spawn.h` is the private implementation header for Newlib's `posix_spawn.c`, defining the internal representations of spawn attributes and file actions.

## Important APIs/data structures
It defines `struct __posix_spawnattr` with flags, process group, scheduler parameters and policy, signal defaults, and signal mask. It defines `struct __posix_spawn_file_actions` containing an `STAILQ` head. It also defines `posix_spawn_file_actions_entry_t`, whose `fae_action` enum distinguishes `FAE_OPEN`, `FAE_DUP2`, `FAE_CLOSE`, `FAE_CHDIR`, and `FAE_FCHDIR`, and whose union stores open paths/flags/modes, dup targets, chdir paths, or fchdir descriptors.

## Control flow
There is no runtime control flow. The header uses field-alias macros such as `fae_path`, `fae_oflag`, `fae_mode`, `fae_newfildes`, `fae_dir`, and `fae_dirfd` to simplify access to union members in `posix_spawn.c`.

## Dependencies
The header includes `<sys/cdefs.h>`, `<sys/sched.h>`, `<sys/signal.h>`, `<sys/types.h>`, and `<sys/queue.h>`. It assumes public `<spawn.h>` typedefs point to or are compatible with these private structures.

## Integration points
`posix_spawn.c` includes this header to allocate, populate, replay, and destroy file action and attribute objects. The structures are the internal ABI between public spawn functions and their implementation.

## Risks
Changing structure layouts can break ABI if public typedefs expose object sizes or if applications allocate these objects indirectly according to Newlib headers. Union alias macros can obscure ownership: `FAE_OPEN` and `FAE_CHDIR` allocate strings that destroy must free.

## Test/build signals
Build signals include successful compilation of all spawn functions and matching public typedef declarations. Tests should exercise every action enum so each union branch is populated, replayed, and destroyed correctly.
