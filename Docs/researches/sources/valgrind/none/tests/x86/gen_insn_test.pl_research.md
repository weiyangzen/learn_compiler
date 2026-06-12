# Research: sources/valgrind/none/tests/x86/gen_insn_test.pl

## Purpose
This Perl generator reads declarative x86 instruction-test descriptions and emits a C test program. The generated program executes instructions with specified register, memory, immediate, EFLAGS, and FPU-state inputs, then checks expected outputs.

## Important APIs/Data Structures
Global hashes `%ArgTypes`, `%SubTypeFormats`, `%SubTypeSuffixes`, `%RegNums`, and `%RegTypes` map declarative test syntax to generated C unions, printf formats, literal suffixes, and register allocation. `@IntRegs` defines preferred integer-register allocation. The generated C defines `reg8_t`, `reg16_t`, `reg32_t`, `reg64_t`, and `reg128_t` unions plus signal handling for unsupported instructions.

## Control Flow
The script first prints a C prologue containing type definitions, comparison helpers, state storage, and SIGILL handling. It then reads stdin line by line, skips comments, parses each instruction description into presets, arguments, and expected results, allocates registers, emits a static C test function, and records the generated function name. After all input is processed, it prints a C `main` that installs the SIGILL handler, calls every generated test, and exits zero.

## Dependencies
The script depends on Perl 5.006 with `strict` and `warnings`. The generated C depends on `<math.h>`, `<setjmp.h>`, `<signal.h>`, `<stdio.h>`, and `<stdlib.h>`, plus GCC inline assembly for the tested instruction forms.

## Integration Points
This generator is intended to consume local `.def` instruction-description files and produce C sources used by the Valgrind x86 instruction tests. It bridges compact instruction metadata and executable semantic checks.

## Risks
The parser is regex-based and intentionally narrow; small syntax changes in `.def` files can cause hard `die` failures. Register allocation must avoid conflicts among presets, operands, and results. Floating-point comparisons use tolerances, so they are approximate by design. Generated inline assembly is compiler- and architecture-specific.

## Test/Build Signals
Generator success is valid C emitted to stdout and no Perl parse errors. Generated-program success prints per-test `ok` lines or tolerated unsupported-instruction messages; failures print mismatched registers, flags, FPU control/status words, or memory result details.
