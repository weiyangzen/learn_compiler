# Research: sources/valgrind/none/tests/mips64/msa_comparison.c

## Purpose

This file is a standalone Valgrind `none/tests` C test for MIPS64 MSA comparison instructions. It exercises vector compare-equal, compare-less-or-equal, compare-less-than, immediate compare variants, and MSA branch-on-zero/nonzero forms, then prints deterministic textual output that can be checked by the surrounding test harness.

The executable is meaningful only when compiled with MSA support. The body of `main` is gated by `#if defined(__mips_msa)`; otherwise it prints `This test requires MSA extension.` and exits successfully.

## Important APIs/Data Structures

- `data[32]`: 32 `unsigned long long` words, treated as 16 128-bit vector inputs. The values cover zeros, all-ones, signed boundaries, repeated byte/halfword patterns, byte ramps, and mixed constants useful for signed and unsigned comparisons.
- `out[2]`: two 64-bit words used as the 128-bit destination buffer after each vector comparison test.
- `outi`: scalar `unsigned int` result slot used by branch-control tests to record an accumulated path sum.
- `TEST_3R(instruction, offset1, offset2, WD, WS, WT)`: inline-assembly harness for three-vector-register comparison forms such as `ceq.*`, `cle_s.*`, `cle_u.*`, `clt_s.*`, and `clt_u.*`.
- `TEST_I5(instruction, offset, WD, WS, imm)`: inline-assembly harness for vector-register plus 5-bit immediate comparison forms such as `ceqi.*`, `clei_*.*`, and `clti_*.*`.
- `TEST_COP1(instruction, offset, WT)`: inline-assembly harness for MSA branch forms `bz.*` and `bnz.*`; despite the name, it tests control-flow behavior rather than COP1 floating-point operations.

The test invokes 48 instruction forms, 32 cases each: `ceq`, `cle_s`, `cle_u`, `clt_s`, `clt_u`, `ceqi`, `clei_s`, `clei_u`, `clti_s`, and `clti_u` over `.b/.h/.w/.d` widths, plus `bz` and `bnz` over `.b/.h/.w/.d/.v`.

## Control Flow

`main` contains a long generated sequence of macro invocations under `__mips_msa`. There is no data-dependent C control flow beyond that compile-time feature gate. Each macro invocation:

1. Loads one or two 128-bit vectors from `data` using `ld.d`.
2. Optionally initializes the destination register by loading and inverting bytes with `xori.b`, which helps reveal partial-write bugs.
3. Executes the target MSA instruction with fixed vector registers or immediates.
4. Stores the destination vector with `st.d`, or stores the scalar branch accumulator with `sw`.
5. Prints the instruction spelling, operands, source data, and result.

`TEST_COP1` deliberately uses assembler labels and unconditional branches around the tested `bz.*`/`bnz.*` instructions. It accumulates constants in `$t1` along taken and not-taken paths so the printed `sum` captures whether the MSA branch condition and delay-slot behavior matched expectations.

## Dependencies

- Standard C library: `stdio.h` for `printf`.
- MIPS64 GNU-style inline assembly with MSA mnemonics and MSA vector registers `w0` through `w31`.
- MIPS general-purpose temporary registers `$t0` and `$t1`.
- Compiler-defined feature macro `__mips_msa`.
- Assembler support for `.set push`, `.set noreorder`, `ld.d`, `st.d`, `xori.b`, and the tested comparison/branch MSA instructions.

## Integration Points

This is part of `sources/valgrind/none/tests/mips64`, so it integrates with Valgrind's architecture-specific regression tests rather than with a library API. Its observable contract is the exact stdout stream produced by the macro sequence. In the larger test setup, that stdout is expected to be compared against a reference output for native and/or Valgrind execution on MIPS64 with MSA.

The file also exercises Valgrind's MIPS64 instruction decoder, translator, register allocation, vector-lane comparison semantics, immediate decoding, all-ones compare result convention, and branch condition handling for MSA vector predicates.

## Risks

- The test is architecture-specific and will not compile usefully unless the compiler, assembler, target ABI, and hardware or emulator all support MSA.
- Inline assembly clobbers only `t0`, `t1`, and `memory`; the macros rely on explicit named MSA registers but do not list vector-register clobbers in a way that a generic compiler can reason about. The fixed-register style is intentional for instruction coverage but fragile under toolchain changes.
- Output is endian-sensitive because the test prints `out[1]` before `out[0]` and loads/stores vector data as pairs of 64-bit words.
- Generated test density is high: a wrong offset, register number, immediate range, or label collision in one macro call can affect only one printed line, making failures noisy but localized.
- `TEST_COP1` embeds labels made from instruction and register tokens; this depends on the current token spellings remaining assembler-label-safe after macro concatenation.

## Test/Build Signals

- Compile signal: the file should compile on MIPS64 with MSA enabled and define `__mips_msa`; without it, it builds the fallback message path.
- Runtime signal: successful execution prints one line per generated test case, including vector results for comparison/immediate forms and `sum` values for branch forms, then returns `0`.
- Regression signal: stdout should be stable for a fixed assembler, ABI, and endian configuration. Any semantic change in Valgrind's MSA comparison or branch implementation should surface as changed output lines.
- Local research signal: no build or test was run for this report because the current environment is not assumed to be a MIPS64 MSA target.
