# Research: sources/valgrind/none/tests/amd64/bmi.c

## Purpose

`bmi.c` is an AMD64 BMI/BMI2 instruction regression test. It compares register and memory operand variants for bit-manipulation instructions and checks that results and relevant flags match expected hardware behavior across a deterministic sequence of 64-bit and 32-bit inputs.

## Important APIs and Data Structures

- Type aliases: `ULong` and `UInt`.
- Instruction helpers include `do_andn64/32`, `do_mulx64/32`, `do_sarx64/32`, `do_shlx64/32`, `do_shrx64/32`, `do_rorx64/32`, `do_blsi64/32`, `do_blsmsk64/32`, `do_blsr64/32`, `do_bextr64/32`, `do_bzhi64/32`, `do_pdep64/32`, and `do_pext64/32`.
- Helpers return result values through output pointers and, for flag-setting instructions, return masked flag state through `UInt* flags`.
- Inline assembly captures flags with `pushfq`/`popq` and masks comparisons with `0x8d5`, covering the tested condition bits.

## Control Flow

Each helper executes the relevant instruction in at least two operand forms, generally register and memory variants. It stores the result from one form, repeats through the other form, compares results, and prints diagnostic text if variants differ or if flags change unexpectedly for instructions that should not modify the tracked flags.

`main()` walks deterministic decreasing or transformed values in repeated `while (1)` loops. For each instruction family it calls the corresponding helper, prints a compact result line, shifts input values, and stops that family when the primary input reaches zero.

## Dependencies

The source includes `<stdio.h>`. It requires GNU C inline assembly and AMD64 assembler/runtime support for BMI and BMI2 instructions such as `andn`, `mulx`, `sarx`, `shlx`, `shrx`, `rorx`, `blsi`, `blsmsk`, `blsr`, `bextr`, `bzhi`, `pdep`, and `pext`.

## Integration Points

The file is standalone and uses stdout as its integration surface. It fits into the Valgrind AMD64 `none` tests as a semantic comparison between instruction forms, with embedded self-check messages for register/memory mismatch and flag preservation/regression.

## Risks

- BMI and BMI2 support varies by CPU. Running without support will fail before producing meaningful semantic output.
- The inline assembly uses precise register choices and flag capture; clobber mistakes can invalidate comparisons.
- Some instructions intentionally do not affect flags, while others define selected flags. The test masks only chosen bits, so expanding flag coverage would need careful expected semantics.
- 32-bit forms write into 64-bit result storage; zero-extension and high-bit handling are central to correctness.

## Test and Build Signals

Expected output is a deterministic sequence of result lines and no embedded mismatch diagnostics. Important failure signals are assembler rejection, illegal instruction traps, `Difference between r and m variants`, `Difference between m-variants`, or `Flags changed`.
