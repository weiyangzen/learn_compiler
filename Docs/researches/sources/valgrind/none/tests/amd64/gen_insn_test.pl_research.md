# Research: sources/valgrind/none/tests/amd64/gen_insn_test.pl

## Purpose

This Perl script is a source generator for amd64 instruction tests. It reads compact `.def` rows from stdin and emits a complete C program that initializes operands, executes one instruction per generated function, captures selected results, compares them with expected values, and prints `ok`, `not ok`, or `failed`. The listed `insn_basic.def` and `insn_fpu.def` files are examples of the input language this generator consumes.

## Important APIs/Data Structures

- `%ArgTypes` maps abstract operand kinds such as `r8`, `r64`, `xmm`, `m128`, `st`, `rflags`, `fpucw`, and `fpusw` to generated C union types.
- `%SubTypeFormats` and `%SubTypeSuffixes` control generated printf formats and literal suffixes for signed, unsigned, float, and double subfields.
- `%RegNums` maps architectural register names to generator allocation slots, including integer and x87 stack registers.
- `%RegTypes` maps named integer registers such as `al`, `ax`, `eax`, and `rax` to operand sizes.
- `@IntRegs`, `@mmregs`, `@xmmregs`, and `@fpregs` provide deterministic scratch-register allocation.
- The emitted C types `reg8_t`, `reg16_t`, `reg32_t`, `reg64_t`, and `reg128_t` are unions exposing byte, word, dword, qword, float, and double views.
- The generated C helper functions `eq_float` and `eq_double` compare floating results with a relative tolerance.

## Control Flow

The script first prints a C prologue containing headers, register unions, a `sigjmp_buf`, a `SIGILL` handler, and floating comparison helpers. It then reads each non-comment input line. A row is parsed as an instruction name, optional presets before `:`, operand arguments, and optional expected results after `=>`.

For each row, the generator creates a uniquely numbered static test function. It parses presets for named registers, x87 stack values, `rflags`, `fpucw`, and `fpusw`; parses operands for registers, memory pseudo-operands, x87 registers, and immediates; allocates physical registers; parses expected results; and emits inline assembly. The generated assembly loads presets and operands, optionally edits flags and FPU control word, emits the instruction under test, stores requested results, captures flags/control/status words when requested, clears direction state with `cld`, and returns to C comparison logic.

If a generated instruction raises `SIGILL`, the signal handler long-jumps back and the test prints `... failed`. If results are present, generated C compares them and prints either `... ok` or `... not ok` with detailed expected/actual diagnostics. At the end, the script prints `main()`, installs the `SIGILL` handler, calls every generated test in input order, and exits with status 0.

## Dependencies

The script requires Perl 5.006 with `strict` and `warnings`. The generated C program depends on `math.h`, `setjmp.h`, `signal.h`, `stdio.h`, and `stdlib.h`, GCC-compatible inline assembly, amd64 register names, x87 instructions, and signal behavior. The input language assumes AT&T operand order because the emitted assembly uses AT&T syntax and percent-prefixed register names.

## Integration Points

The generator is the bridge between declarative `.def` files and executable Valgrind regression binaries. Each input row becomes one named C test, preserving the instruction mnemonic in the generated function name and output line. It integrates with `insn_basic.def` for integer/flag instructions and with `insn_fpu.def` for x87/FPU state instructions. Generated stdout provides the harness oracle, while `SIGILL` handling allows unsupported instructions to be reported deterministically instead of crashing the whole test binary.

## Risks

The parser is regex-driven and deliberately narrow; new operand syntax must fit the existing patterns or the script dies. Register allocation is deterministic but manual, so adding cases that overuse a register class can collide or exhaust scratch registers. Floating comparisons use a tolerance rather than exact bit checks, which is appropriate for broad generated coverage but weaker than bit-precise tests. Some generated flag-mask logic uses host integer formatting and masking, so care is needed for 64-bit signedness and literal suffixes. The generator exits with status 0 even when individual tests print `not ok` or `failed`, so harness output comparison is required.

## Test/Build Signals

A successful generation run prints valid C to stdout without `Can't parse ...` or `Register ... already used` diagnostics. A successful generated-test build requires an amd64 compiler/assembler accepting the emitted inline assembly. Runtime signal is line-oriented: every generated function prints `<test> ... ok`, `<test> ... not ok`, or `<test> ... failed`; `not ok` lines include detailed mismatches. Because process exit is always zero, stdout comparison is the meaningful pass/fail signal.
