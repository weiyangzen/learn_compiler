# Research: sources/nasm/test/ccmp2.asm

## Purpose
Focused conditional-compare mnemonic regression using `ccmpl` and overflow/carry-like symbolic forms under 64-bit default-relative mode.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 64-bit; directives/pseudo-ops: `bits`, `default`; instructions/macros invoked: `ccmpl`, `ofcf1`, `ofcf2`.

## Control Flow
The fixture is mostly declarative: NASM parses mode/output directives, validates operands or data constants, resolves any expressions, and emits or rejects the line according to the selected backend. Control flow inside the assembled program is minimal; the regression signal comes from encoding, data layout, or diagnostics.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings.

## Test/Build Signals
line count: 11; byte count: 370; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
