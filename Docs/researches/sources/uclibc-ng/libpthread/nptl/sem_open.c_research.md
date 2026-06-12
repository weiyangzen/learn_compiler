# Research: sources/uclibc-ng/libpthread/nptl/sem_open.c

## Purpose
This file implements `sem_open` for named POSIX semaphores and the hidden support used to locate the shared-memory filesystem and de-duplicate process-local mappings. It translates a user semaphore name into a file below the discovered `sem.` directory, opens or creates that file, maps one `sem_t`, and records the mapping in an in-process search tree.

## Important APIs/Data Structures
- Public API: `sem_open(const char *name, int oflag, ...)` returns a mapped `sem_t *` or `SEM_FAILED`.
- Hidden helpers: `__where_is_shmfs`, `__sem_search`, and the internal `check_add_mapping` path.
- Global state: `mountpoint`, `__namedsem_once`, `__sem_mappings`, and `__sem_mappings_lock` coordinate mount discovery and mapping reuse.
- `struct mountpoint_info` and `struct inuse_sem` come from `semaphoreP.h`; `struct new_sem` is used to initialize the on-disk semaphore payload before mapping.

## Control Flow
- `sem_open` first runs `INTUSE(__pthread_once)(&__namedsem_once, __where_is_shmfs)` so mount discovery happens once.
- It strips leading slashes, rejects an empty final name, and builds `mountpoint.dir + name` on the stack.
- For existing opens, it uses `open64` with `O_NOFOLLOW | O_RDWR`, then calls `check_add_mapping`.
- For creation, it reads `mode_t` and initial value from varargs, validates against `SEM_VALUE_MAX`, writes an initialized `sem_t` to a generated temporary file, maps it, links it atomically to the final name, and either reuses an existing mapping or inserts the new one.
- `check_add_mapping` uses `fstat64`, locks `__sem_mappings_lock`, searches by device/inode/name with `tfind`, inserts via `tsearch`, and unmaps a redundant mapping when another thread already installed one.

## Dependencies
- libc/POSIX calls and wrappers: `statfs`, `setmntent`, `getmntent_r`, `open64`, `write`, `mmap`, `link`, `unlink`, `munmap`, `close`, `fstat64`.
- NPTL primitives: `pthread_once_t`, low-level `lll_lock`/`lll_unlock`, and internal syscall wrappers.
- Filesystem constants from `linux_fsinfo.h`, plus temporary-name support from `tempname.h`.

## Integration Points
- `sem_unlink.c` reuses `mountpoint` and `__where_is_shmfs` to build the same name space.
- `sem_close`/other semaphore code must honor `__sem_mappings` reference counts and tree identity, because this file increments `refcnt` for reused mappings.
- The build must provide a tmpfs/shmfs-backed directory; otherwise `sem_open` reports `ENOSYS`.

## Risks
- Name handling only strips leading slashes; caller-visible validation of embedded slashes or path length is not performed here.
- Temporary-file creation, linking, mapping, and tree insertion are tightly ordered; errors can leak a tmp file name or leave errno from the final failing operation.
- Mapping identity depends on `(dev, ino, name)`, so filesystem semantics and hard-link behavior matter.
- Concurrency safety depends on both the once-only mount discovery and `__sem_mappings_lock` around the search tree.

## Test/Build Signals
- Exercise `sem_open` with existing, create, `O_CREAT|O_EXCL`, invalid `/`, and value greater than `SEM_VALUE_MAX` cases.
- Run concurrent opens of the same name and verify a single mapping is refcounted rather than duplicated.
- Build signals include successful resolution of `struct new_sem`, low-level lock macros, temp-name helpers, and shmfs constants.
