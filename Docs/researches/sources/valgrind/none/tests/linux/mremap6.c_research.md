# Research: sources/valgrind/none/tests/linux/mremap6.c

## Purpose
This shared-memory `mremap()` test grows a 1 MB SysV attachment to 2 MB with movement allowed. It packages the shared-memory creation in a helper and keeps the main scenario focused.

## Important APIs/data structures
The global `static int shmid` records the current shared memory id. `mkmap()` uses `shmget()` and `shmat()` to allocate and attach a segment. `main()` uses `mremap()` with `MREMAP_MAYMOVE` and `shmctl(IPC_RMID)` for cleanup.

## Control flow
`main()` calls `mkmap(1024*1024)`, remaps the returned address to `2048*1024`, asserts success, removes the SysV shared memory object by the saved `shmid`, and returns 0.

## Dependencies
The source depends on GNU/Linux mapping APIs and SysV IPC. Unlike `mremap4.c` and `mremap5.c`, it uses byte sizes rather than explicit 4096-page multipliers.

## Integration points
It tests Valgrind's handling of a moving grow remap for a shared-memory-backed mapping and subsequent IPC removal. This is a useful focused variant of the broader shared-memory remap cases.

## Risks
If shared memory allocation or remap growth is not supported by the runtime environment, assertions abort. The file tracks only one `shmid`, so the helper is not designed for multiple outstanding mappings.

## Test/build signals
Build requires SysV IPC and `mremap()` definitions. Runtime success is silent normal exit with all assertions passing.
