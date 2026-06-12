# Research: sources/valgrind/none/tests/amd64/insn_fpu.def

## Purpose

This file is declarative x87/FPU test data for `gen_insn_test.pl`. It covers floating-point stack operations, arithmetic, comparisons, integer/floating conversions, rounding-control effects, constants, stack pops, and FPU status/control word observations. Each row is meant to generate one C test for Valgrind's amd64 x87 decoder and execution model.

## Important APIs/Data Structures

- Rows follow the same generator format as `insn_basic.def`: `instruction [presets :] [arguments] [=> results]`.
- x87 stack operands are written as `stN.ps[...]` or `stN.pd[...]`, using single-precision or double-precision subtypes in the generator's union model.
- Memory operands use descriptors such as `m16.sw[...]`, `m32.sd[...]`, `m32.ps[...]`, `m64.sq[...]`, and `m64.pd[...]`.
- FPU control-word presets such as `fpucw[0xc00,0x400]` select rounding modes for instructions like `fist*` and `frndint`.
- FPU status-word expectations such as `fpusw[0x4700,0x4000]` validate comparison condition-code results.
- `rflags[mask,set]` appears for x87 compare-and-set-flags instructions such as `fcomi`, `fcomip`, `fucomi`, and `fucomip`.

## Control Flow

The file has no executable control flow; row order determines generated-test order. It begins with `fnop`, then exercises sign/absolute-value and arithmetic families: `fabs`, `fadd*`, `fiadd*`, `fdiv*`, `fidiv*`, reverse divide, loads, constants, multiply, round, subtract, reverse subtract, and `fxch`. Several groups repeat the same conceptual operation across memory, register-stack, pop, integer-input, single-precision, and double-precision encodings.

When consumed by `gen_insn_test.pl`, each row causes the generated C harness to load the requested x87 stack state, optionally modify the FPU control word, execute the instruction, store selected stack results or status/control words, and compare them. Pop variants are represented by expecting results in shifted stack positions, such as `st1` becoming the visible `st0` after a pop.

## Dependencies

This file depends on `gen_insn_test.pl` for parsing, register-stack setup, result capture, floating comparison tolerance, and output formatting. The generated tests depend on x87 support in the assembler and runtime environment. Numeric expectations assume the generator's single/double literal suffixes and relative comparison helpers rather than exact x87 extended-precision bit comparisons.

## Integration Points

The file is an input contract for the generated `insn_fpu` test. It integrates with Valgrind by turning compact x87 semantic cases into concrete inline assembly executions. The important external signal is generated stdout, where each row maps to a numbered test result. The data also complements the handwritten `fxtract.c` by covering broad x87 behavior while `fxtract.c` focuses deeply on one instruction and subnormal/special cases.

## Risks

The generator models x87 values through float and double C unions, while real x87 internally uses extended precision; expected values therefore rely on tolerance and may not catch low-level precision differences. Rounding-mode tests are sensitive to correct `fpucw` setup and restoration behavior in the generated harness. Stack-pop semantics are easy to encode incorrectly because expected register names refer to post-instruction stack positions. Status-word masks validate selected condition bits and may not cover all exception/status behavior.

## Test/Build Signals

Generation must parse all active rows without `Can't parse` diagnostics. The generated C must assemble x87 instructions and link with the math helpers emitted by `gen_insn_test.pl`. Runtime success is line-oriented `... ok` output for every generated case; `... not ok` includes mismatched values or masked status/flag words, while `... failed` indicates `SIGILL` or unsupported instruction execution. This `.def` file should remain pure test data and should not contain checklist progress markers.
