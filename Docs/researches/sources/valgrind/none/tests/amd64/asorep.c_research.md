# Research: sources/valgrind/none/tests/amd64/asorep.c

## Purpose
Tests address-size override behavior for amd64 repeated string operations. It ensures `addr32 rep`/`repe`/`repne` instructions truncate effective addresses and counters as expected.

## Important APIs/Data Structures
Global buffers `buf1` and `buf2` provide low-address memory operands. Local registers `rdi`, `rsi`, `rcx`, and `rax` capture post-instruction state. Inline assembly covers `addr32 rep movsb`, `addr32 rep stosw`, `addr32 lodsl`, `addr32 repe cmpsb`, `addr32 repne scasw`, and `addr32 repe scasw`.

## Control Flow
`main` first exits early if the static buffers are not below 4 GiB. It then constructs high 64-bit pointer values whose low 32 bits refer to the buffers, executes each address-size-overridden string instruction, and verifies memory contents plus final register values. Any mismatch prints a specific error to stderr.

## Dependencies
Depends on amd64 address-size override semantics, static buffers being placed below 4 GiB, GCC inline assembly constraints, `memcpy`, `memcmp`, and `stdint.h`.

## Integration Points
Built conditionally by `amd64/Makefile.am` when `BUILD_ADDR32_TESTS` is true. It is paired with `asorep.vgtest` and `asorep.stderr.exp`.

## Risks
Coverage is skipped when buffers are above 4 GiB, making placement significant. The test relies on exact REP counter truncation and post-register behavior, so compiler or ABI changes around inline assembly constraints can affect results.

## Test/Build Signals
Passing output is no stderr and exit zero. Failures print one of the `addr32 ... wrong` messages identifying the instruction family that misbehaved.
