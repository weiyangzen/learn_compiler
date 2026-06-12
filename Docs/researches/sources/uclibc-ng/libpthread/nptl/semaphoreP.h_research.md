# Research: sources/uclibc-ng/libpthread/nptl/semaphoreP.h

## Purpose
This private header shares hidden named-semaphore state between implementation files. It defines the mount-point record and the in-use mapping record used to avoid mapping the same named semaphore multiple times in one process.

## Important APIs/Data Structures
- `struct mountpoint_info` stores `dir` and `dirlen` for the discovered shmfs semaphore prefix.
- `struct inuse_sem` stores `dev`, `ino`, `refcnt`, mapped `sem_t *`, and a flexible trailing `name` used as a search-tree key.
- Hidden externs: `mountpoint`, `__namedsem_once`, `__sem_mappings`, `__sem_mappings_lock`, `__where_is_shmfs`, and `__sem_search`.

## Control Flow
- This header has no runtime control flow; it defines shared contracts used by the C files.
- The expected runtime sequence is mount discovery through `__where_is_shmfs`, then protected lookup/insertion in `__sem_mappings` using `__sem_search`.

## Dependencies
- Includes public `semaphore.h` for `sem_t` and `pthreadP.h` for hidden pthread and low-level locking declarations.
- Uses `dev_t`, `ino_t`, and `pthread_once_t` via included headers.

## Integration Points
- `sem_open.c` defines the hidden objects and uses `struct inuse_sem` in `tsearch`/`tfind` mapping management.
- `sem_unlink.c` uses the mount-point state and once initializer to construct semaphore paths.
- Other semaphore lifecycle code can use the mapping tree and lock to close or refcount mappings consistently.

## Risks
- `char name[0]` relies on GNU-style flexible trailing storage; allocation sizes must include the name bytes.
- The hidden globals are synchronization-sensitive; direct users must hold `__sem_mappings_lock` when mutating the tree.
- Any ABI change to `sem_t` or `struct new_sem` must still match how `sem_open.c` writes the mapped file.

## Test/Build Signals
- Build should confirm all hidden symbols are defined exactly once and visible to the named semaphore implementation.
- Mapping lifecycle tests should validate refcount and search-key behavior across repeated `sem_open`/close paths.
