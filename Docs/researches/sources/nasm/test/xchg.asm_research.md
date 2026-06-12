# Research: sources/nasm/test/xchg.asm

## Purpose
Exhaustive XCHG encoding regression across 16-, 32-, and 64-bit modes for accumulator, general registers, extended registers, and memory operands.

## Important APIs/Data Structures
Macro x emits xchg operand permutations. Uses BITS switches, MEM macro redefinitions, ALIGN 64, 8/16/32/64-bit registers, high-byte registers, SPL/BPL/SIL/DIL, and r8-r15.

## Control Flow
For each register pair the macro emits both operand orders, self-exchange, and memory/register exchanges; mode changes expand the register set.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Accumulator-short-form optimization and REX/high-byte register interactions are easy to regress. -O0 and -Ox should remain intentionally comparable.

## Test/Build Signals
Metadata compares flat binary output for unoptimized and optimized runs.
