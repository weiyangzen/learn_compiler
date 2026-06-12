# Research: sources/valgrind/memcheck/tests/x86-solaris/context_sse.c

## Purpose
This test verifies SSE/XMM register definedness and restoration across Solaris x86 signal delivery.

## Important APIs and Data Structures
It uses `upad128_t` from `config.h`, `ucontext_t`, Solaris `fpchip_state.xmm[]`, and inline SSE instructions. Static `x0` is an undefined 128-bit zero, while `d0` is a defined zero vector.

## Control Flow
`main` initialises XMM registers with a mixture of defined and undefined vectors, triggers SIGUSR1 via `SYS_kill`, and stores post-return XMM registers to `out`. The handler captures the context and overwrites saved XMM0/XMM1 with defined and undefined vectors to test restoration.

## Dependencies
It depends on Solaris x86 floating-point context layout, conditional `SOLARIS_FPCHIP_STATE_TAKES_UNDERSCORE`, SSE availability, and Valgrind's context save/restore modeling.

## Integration Points
The test is built by the x86 Solaris Makefile and compared against expected stdout/stderr. It complements GPR and x87 context tests.

## Risks
The use of `_q` fields and fpchip-state type names is platform-specific. Incorrect alignment, missing SSE support, or context-layout changes can invalidate the test.

## Test/Build Signals
Passing output shows expected defined XMM lanes in the handler and after return, while Memcheck reports undefined uses for the lanes seeded from `px[0]` and `py[0]`.
