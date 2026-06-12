# Research: sources/valgrind/none/tests/mips64/load_indexed_instructions.c

## Purpose
This file tests MIPS indexed load instructions that are available on Octeon2 or DSP-capable configurations. It exercises `ldx`, `lbux`, `lwx`, and `lhx` using a fixed 256-entry memory table.

## Important APIs/data structures
The main data structure is `const int reg_val[256]`, a deterministic table of 32-bit values. The local `TEST1(instruction, offset, mem)` macro moves the base pointer and byte offset into registers, executes `instruction $t2, $t1($t0)`, moves the loaded value to a C `unsigned long`, and prints the instruction, offset, and output.

## Control flow
`main()` is guarded by `(_MIPS_ARCH_OCTEON2) || (__mips_dsp)`. When enabled, it runs four loops. Each loop walks offsets from `8` through `255` in steps of `8` and invokes `TEST1()` with one indexed-load mnemonic. When the guard is false, the program returns without emitting instruction trace output.

## Dependencies
The file includes only `stdio.h`. It does not use shared local macro headers. Its external dependencies are the compiler-defined architecture macros and assembler support for the indexed instruction mnemonics.

## Integration points
This is a specialized Valgrind decoder/execution test for indexed loads outside the base MIPS64 load/store set. Its stdout should pair with expected files that distinguish Octeon/DSP-capable and non-capable targets.

## Risks
The test has no runtime feature detection; it relies entirely on compile-time macros to avoid unsupported instructions. The memory table is typed as `int`, while outputs are printed as `unsigned long`, so sign extension and zero extension behavior are part of the tested surface and must be interpreted per instruction. The macro declares `memory` clobbered, but because it only loads, unexpected optimizer behavior is mostly constrained by the volatile assembly.

## Test/build signals
On enabled targets, a valid run prints repeated `instruction :: offset` lines for all four indexed-load forms. On non-Octeon/non-DSP targets, a minimal run with no instruction trace is expected. Build failures usually indicate assembler or compiler macro mismatches for these target-specific mnemonics.
