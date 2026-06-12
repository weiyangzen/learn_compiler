# Research: sources/valgrind/memcheck/tests/amd64/sse_memory.c

## Purpose
This broad SSE/SSE2 test verifies that vector instructions read only the memory bytes their instruction form requires and produce stable masked results.

## Important APIs/Data Structures
It defines `V128`, `RRArgs`, `RMArgs`, randomization/printing helpers, wrapper macros `Wrapper_RegReg`, `Wrapper_RegMem`, and `TEST_INSN`, plus result masks `AllMask`, `ApproxPS`, and `ApproxSS`.

## Control Flow
Each `TEST_INSN` macro emits register-register and register-memory wrappers plus a `do_<insn>` driver. Drivers run five randomized register-register cases and five register-memory cases using an allocated buffer sized to the instruction's memory operand width, then print masked results.

## Dependencies
It depends on `tests/malloc.h`, SSE/SSE2 inline assembly, deterministic pseudo-random generation, and a large instruction list compiled by the preprocessor.

## Integration Points
Built as `sse_memory` in the amd64 directory and compared to expected stdout. It validates VEX memory access sizing and instruction semantics for many SSE/SSE2 opcodes.

## Risks
The test is sensitive to instruction support and result approximations for reciprocal/rsqrt operations. Incorrect `mem_size` values in the macro calls would test the wrong access width.

## Test/Build Signals
Expected stdout has deterministic `r` and `m` lines per instruction. Mismatches indicate changed instruction results or memory-read behavior.
