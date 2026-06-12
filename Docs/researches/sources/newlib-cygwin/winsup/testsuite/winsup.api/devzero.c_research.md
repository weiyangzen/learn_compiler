# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/devzero.c

## Purpose
This standalone test validates Cygwin `/dev/zero` behavior for reads, writes, seeks, and memory mapping.

## Important APIs and Data Structures
- `main` is the only function.
- Uses a stack `char buf[1024]` for read/write checks.
- Uses `mmap` results for 64 KiB mapping checks.

## Control Flow
The test opens `/dev/zero` read-only, reads 1024 bytes, verifies every byte is zero, checks that `lseek(fd, 4096, 0)` returns zero, and closes. It then opens write-only and verifies a 1024-byte write succeeds. Finally it opens read/write for a private read/write mapping and read-only for a shared read mapping, checking all 65536 mapped bytes are zero in each case.

## Dependencies
- POSIX APIs: `open`, `read`, `write`, `lseek`, `close`, `mmap`, `munmap`.
- Headers: stdio, unistd, stdlib, sys/types, fcntl, and sys/mman.
- Cygwin device implementation of `/dev/zero`.

## Integration Points
This winsup API test verifies a core special device independently of the LTP harness. It is likely run by the testsuite as a normal executable returning zero/nonzero.

## Risks
- `mmap` failure is checked against `(char *)-1` rather than `MAP_FAILED`, though equivalent on common systems.
- It assumes `lseek` on `/dev/zero` returns zero after seeking to offset 4096, which is device-specific.
- Error reporting is direct to stderr, not standardized through `test.h`.

## Test/Build Signals
- Success exits `0` without printing.
- Any failed operation prints a specific stderr message and exits `1`.
