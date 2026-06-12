# Research: sources/valgrind/none/tests/amd64-solaris/coredump_single_thread_sse.c

## Purpose
Produces a controlled core dump to verify that Valgrind records AMD64 XMM/SSE register state in Solaris core files.

## Important APIs/Data Structures
The test defines a 256-byte constant input string and uses inline assembly to load it into `%xmm0` through `%xmm15` with `movupd`. It then faults by writing through `%rax` set to `0x1`.

## Control Flow
`main` calls `outer`, which calls `inner`. `inner` loads all XMM registers from known offsets in the input buffer, triggers a segmentation fault, and exits only via core generation.

## Dependencies
Depends on Solaris AMD64 SSE register support, compiler inline assembly, Valgrind core-dump register capture, and `mdb` floating-point register reporting.

## Integration Points
Built by `amd64-solaris/Makefile.am` and inspected by `coredump_single_thread_sse_mdb`. It extends the general-purpose register core-dump test.

## Risks
String escape contents must remain exactly aligned to 16-byte register chunks. Any compiler or ABI behavior that reuses XMM registers around the inline assembly could invalidate expected state, though clobbers are declared.

## Test/Build Signals
The run should produce `vgcore.*`. The post-check should show expected `%xmm` values from `::fpregs`; failure to core or missing XMM values indicates regression.
