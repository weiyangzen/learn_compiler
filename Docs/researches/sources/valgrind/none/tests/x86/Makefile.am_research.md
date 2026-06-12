# Research: sources/valgrind/none/tests/x86/Makefile.am

## Purpose
Defines the large Automake harness for generic 32-bit x86 none-tests and generated instruction tests.

## Important APIs/Data Structures
`INSN_TESTS`, `EXTRA_DIST`, `check_PROGRAMS`, conditional Automake blocks, per-target flags, and the `.def.c` generation rule are central.

## Control Flow
The makefile includes shared rules, declares generated instruction suites, conditionally includes SSSE3/SSE3/SSE4/LZCNT/MOVBE and assembler-sensitive tests, applies 32-bit MMX/SSE flags, sets special linker/compile flags, and generates `.c` files from `.def` files with Perl.

## Dependencies
Depends on configure feature tests, `gen_insn_test.pl`, expected-output files, 32-bit compiler support, and optional math/pthread libraries for specific targets.

## Integration Points
This is the integration hub for generic x86 decoder, arithmetic, segmentation, FPU, and client behavior tests.

## Risks
The conditional matrix is complex; adding or moving tests can break distribution, generated sources, or unsupported toolchains. Darwin and Sun assembler exceptions are explicitly encoded.

## Test/Build Signals
Build signals include generated instruction sources, compiled `check_PROGRAMS`, and correct inclusion of expected artifacts in `make dist`.
