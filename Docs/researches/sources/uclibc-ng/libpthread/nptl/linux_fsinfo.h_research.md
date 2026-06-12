# Research: sources/uclibc-ng/libpthread/nptl/linux_fsinfo.h

## Purpose
Provides local copies of Linux filesystem magic constants and link-count limits without including kernel headers that would clash with libc types.

## Important APIs/Data Structures
Defines constants such as `SHMFS_SUPER_MAGIC_WITH_MMU`, `SHMFS_SUPER_MAGIC_WITHOUT_MMU`, many `*_SUPER_MAGIC` values, and filesystem link-count maxima.

## Control Flow
No runtime control flow. Consumers compare `statfs().f_type` values against these constants to identify mounted filesystems.

## Dependencies
Self-contained header guarded by `_LINUX_FSINFO_H`. Its values are expected to match Linux kernel headers.

## Integration Points
Used by named semaphore code, especially shmfs/tmpfs detection for `/dev/shm` and fallback mount scanning.

## Risks
Stale magic values can make filesystem detection fail. Because it intentionally duplicates kernel constants, maintenance must track kernel changes without introducing type conflicts.

## Test/Build Signals
Build signal is successful inclusion where kernel headers would be problematic. Runtime signal is named semaphore creation/open behavior on `/dev/shm`, tmpfs, and no-MMU ramfs-backed shm setups.
