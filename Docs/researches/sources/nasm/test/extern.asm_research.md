# Research: sources/nasm/test/extern.asm

## Purpose
Ordering regression for `global` and `extern` declarations. It verifies that labels declared before and after symbol directives retain correct binding.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `global`, `extern`; instructions/macros invoked: `nop`; labels/symbols: `global_before`, `extern_before`, `global_after`, `extern_after`; global declarations: `global_before`, `global_after`; external declarations: `extern_before`, `extern_after`.

## Control Flow
The fixture is mostly declarative: NASM parses mode/output directives, validates operands or data constants, resolves any expressions, and emits or rejects the line according to the selected backend. Control flow inside the assembled program is minimal; the regression signal comes from encoding, data layout, or diagnostics.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 13; byte count: 169; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
