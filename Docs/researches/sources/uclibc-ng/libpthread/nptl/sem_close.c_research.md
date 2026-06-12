# Research: sources/uclibc-ng/libpthread/nptl/sem_close.c

## Purpose
Closes a named semaphore mapping by finding it in the process mapping tree, decrementing its reference count, and unmapping/freeing it when no references remain.

## Important APIs/Data Structures
Exports `sem_close`; uses static walker state `the_sem`/`rec`, `twalk`, `tdelete`, `__sem_mappings`, `__sem_mappings_lock`, `__sem_search`, and `struct inuse_sem`.

## Control Flow
It locks the global semaphore mapping tree, walks the tree looking for the supplied `sem_t *`, decrements the record refcount if found, deletes and `munmap`s/free the record at zero references, otherwise sets `errno = EINVAL` and returns `-1`, then unlocks.

## Dependencies
Depends on `semaphoreP.h`, search-tree APIs, low-level locks, `munmap`, errno, and named semaphore state maintained by sem_open code.

## Integration Points
Pairs with named semaphore open/mapping code and sem_unlink. It does not destroy unnamed semaphores initialized by `sem_init`.

## Risks
The tree walk uses static globals protected by the lock; missing the lock would be unsafe. Invalid semaphore pointers must not unmap arbitrary memory. Refcount correctness prevents leaks and double unmaps.

## Test/Build Signals
Tests should open a named semaphore multiple times, close references one by one, close invalid pointers expecting `EINVAL`, and verify mapping cleanup after last close.
