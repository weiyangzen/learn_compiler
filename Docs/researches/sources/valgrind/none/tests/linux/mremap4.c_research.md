# Research: sources/valgrind/none/tests/linux/mremap4.c

## Purpose
This test verifies shrinking a System V shared-memory attachment with `mremap()`. It exercises a path distinct from anonymous mappings because the source mapping comes from `shmat()`.

## Important APIs/data structures
The file uses `shmget()`, `shmat()`, `mremap()`, `shmctl(IPC_RMID)`, and `assert()`. The shared memory segment is created with `IPC_PRIVATE`, `IPC_CREAT`, `IPC_EXCL`, `S_IRUSR`, and `S_IWUSR`.

## Control flow
`main()` creates a 100-page shared memory object, attaches it, calls `mremap()` to shrink the attachment from 100 pages to 40 pages without `MREMAP_MAYMOVE`, asserts success, removes the shared memory id, and exits.

## Dependencies
The test depends on System V shared memory and Linux `mremap()` support for the resulting mapping. It assumes 4096-byte pages by using fixed `4096` multipliers.

## Integration points
The integration target is Valgrind's handling of shared-memory segment metadata during `mremap()` shrink operations. It also checks cleanup interaction with `IPC_RMID`.

## Risks
Systems without SysV shared memory support or with restrictive IPC limits can fail at `shmget()`. The fixed page-size assumption may be unsuitable on unusual platforms.

## Test/build signals
Build requires SysV IPC and mapping headers. Runtime success is silent normal termination; any failed system call triggers an assertion abort.
