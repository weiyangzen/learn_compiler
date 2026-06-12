# Research: sources/valgrind/none/tests/mmap_o_direct.c

## Purpose

`mmap_o_direct.c` is a small regression test for mapping a file descriptor opened with `O_DIRECT`. It attempts to open its own source file with direct I/O, maps 307 bytes privately read-only if the open succeeds, unmaps, and closes.

## Important APIs/Data Structures

- `O_DIRECT` is enabled through `__USE_GNU` and `<fcntl.h>`, with a fallback definition of `0` when unavailable.
- `fd` is the result of `open("mmap_o_direct.c", O_RDONLY | O_DIRECT)`.
- `m` stores the result of `mmap(NULL, 307, PROT_READ, MAP_PRIVATE, fd, 0)`.

## Control Flow

`main()` opens the relative source filename. If opening fails, the program exits successfully without further work. If it succeeds, it maps 307 bytes, calls `munmap(m, 307)`, and closes the descriptor.

There is no explicit `MAP_FAILED` check before `munmap`; the test relies on Valgrind/libc behavior for this narrow regression path.

## Dependencies

- Headers: `<unistd.h>`, `<fcntl.h>`, `<sys/mman.h>`, and `<stddef.h>`.
- Depends on current working directory containing `mmap_o_direct.c`.
- Uses GNU/Linux `O_DIRECT` when available but degrades to ordinary `open` flags when not defined.
- Requires `mmap`, `munmap`, and `close`.

## Integration Points

- Integrates with Valgrind's none-test syscall coverage around `open` flags and `mmap` of direct-I/O descriptors.
- Checks that Valgrind does not mishandle `O_DIRECT` metadata or reject a mapping path that the kernel accepts.
- The no-output design means success is primarily process exit without Valgrind-visible errors.

## Risks

- Missing `MAP_FAILED` handling can call `munmap((void *)-1, 307)` after a failed mapping.
- `O_DIRECT` support and alignment rules vary by filesystem; the test intentionally skips coverage if `open` fails.
- Relative filename makes execution directory significant.
- Defining `__USE_GNU` inside a source file before including `<fcntl.h>` is libc-specific.

## Test/Build Signals

- Pass signal is normally exit status zero with no stdout/stderr.
- Coverage signal requires the `open` call to succeed; otherwise the test is a no-op.
- Build signal is successful compilation on a platform exposing the mmap and file APIs.
