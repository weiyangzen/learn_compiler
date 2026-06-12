# Research: sources/uclibc-ng/libpthread/nptl/sem_unlink.c

## Purpose
This file implements `sem_unlink`, removing a named semaphore from the same tmpfs/shmfs namespace used by `sem_open`. It is intentionally narrow: discover the semaphore directory, normalize the name, build the backing file path, and call `unlink`.

## Important APIs/Data Structures
- Public API: `sem_unlink(const char *name)` returns `0` on unlink success and `-1` with errno on failure.
- Shared state: `mountpoint` and `__namedsem_once` are declared in `semaphoreP.h` and initialized by `__where_is_shmfs`.
- Path construction uses `mountpoint.dir`, `mountpoint.dirlen`, `strlen`, `alloca`, and `mempcpy`.

## Control Flow
- The function runs `INTUSE(__pthread_once)(&__namedsem_once, __where_is_shmfs)` before using `mountpoint`.
- If no mount point was found, it sets `ENOSYS` and returns `-1`.
- It strips leading slashes from `name`; if the remaining name is empty, it sets `ENOENT`.
- It builds the full path and calls `unlink`; an `EPERM` result is translated to `EACCES`.

## Dependencies
- Depends on `semaphoreP.h` for hidden semaphore namespace state and `pthreadP.h` transitively.
- Uses libc functions from `errno.h`, `stdlib.h`, `string.h`, and `unistd.h`.
- Depends behaviorally on `sem_open.c` using the same `mountpoint.dir + name` convention.

## Integration Points
- This is the removal side of the named semaphore API exported by `semaphore.h`.
- Open mappings are not touched here; existing mapped `sem_t` objects can remain valid until closed, while the name is removed from the filesystem.
- Error translation to `EACCES` makes permission failure match the API contract expected by callers.

## Risks
- The code mirrors `sem_open` name normalization, so any mismatch between the two would break unlinkability.
- It does not inspect or lock `__sem_mappings`; removal is name-level only and relies on filesystem lifetime rules.
- `alloca` sizing depends directly on the user-provided name length.

## Test/Build Signals
- Test unlink of a valid semaphore, a missing semaphore, `/`, and a permission-denied backing file.
- Build should confirm `INTUSE(__pthread_once)`, `mountpoint`, and `__where_is_shmfs` resolve from the semaphore support objects.
