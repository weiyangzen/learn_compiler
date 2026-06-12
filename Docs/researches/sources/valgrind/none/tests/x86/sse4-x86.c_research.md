# Research: sources/valgrind/none/tests/x86/sse4-x86.c

## Purpose

`sse4-x86.c` is a 32-bit x86 SSE4.1/SSE4.2 test driver adapted from the amd64 variant. It supplies x86-specific macro wrappers and direct tests for `pinsrd`, `ptest`, and 16/32-bit `popcnt`, then calls broader SSE4 common tests.

## Important APIs/Data Structures

The file defines macros `DO_imm_r_to_rscalar`, `DO_imm_r_to_mscalar`, `DO_imm_r_to_mandrscalar`, `DO_imm_rscalar_to_r`, `DO_imm_mscalar_to_r`, and `DO_imm_mandrscalar_to_r`. It includes `../sse4-common.h`, which supplies types and helpers inferred from use: `ULong`, `UInt`, `Int`, `V128`, `randULong`, `randUInt`, `showIAG`, `showIGVV`, `showV128`, `do64HLtoV128`, `fives`, `zeroes`, and many `test_*` functions.

## Control Flow

The macro wrappers set up XMM registers and scalar memory/register operands, execute an immediate-form SSE4 instruction, store results, and print them through common display helpers. `test_PINSRD` runs `pinsrd` for immediates 0 through 3. `test_PTEST` iterates an 8-by-8 matrix of 128-bit inputs, executes `ptest`, captures flags, and prints masked flags. `test_POPCNTL_x86` and `test_POPCNTW_x86` run register and memory source forms over deterministic random blocks. `main` calls all local and common SSE4 tests in sequence.

## Dependencies

The file depends on SSE4-capable assembler support, 32-bit x86 inline assembly, `<string.h>` functionality provided by the included common header, and the unlisted `../sse4-common.h` test framework. It manipulates `%esp` around `ptest` and uses XMM registers, `%eax`, `%ecx`, `%edi`, and `%edx`.

## Integration Points

It integrates with Valgrind's SSE4 decoder and IR helpers for immediate operands, scalar insertion/extraction, vector comparisons, blend/min/max/multiply common tests, `ptest` flag setting, and `popcnt` flag/result behavior on x86.

## Risks

Risks include reliance on the common header contract, stack adjustment around `ptest`, host feature gating for SSE4 and POPCNT, and flag-mask mistakes for `ptest`/`popcnt`. Because macros emit textual instruction names, assembler syntax support is part of the test surface.

## Test/Build Signals

Good signals are successful 32-bit compilation with SSE4 support and deterministic printed output for all called tests. Key local signals are correct `pinsrd` lane insertion, `ptest` flags masked with `0x8D5`, and matching register/memory `popcntl` and `popcntw` results.
