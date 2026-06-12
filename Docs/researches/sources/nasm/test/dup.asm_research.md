# Research: sources/nasm/test/dup.asm

## Purpose
Duplication/grouped-initializer regression for initialized and reserved data directives. It covers `db`/`dw`/`dd` plus `resb`/`resw`/`resq` tuple-like syntax.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 32-bit; directives/pseudo-ops: `bits`, `db`, `dw`, `dd`, `resb`, `resw`, `resq`; instructions/macros invoked: none visible.

## Control Flow
The fixture is mostly declarative: NASM parses mode/output directives, validates operands or data constants, resolves any expressions, and emits or rejects the line according to the selected backend. Control flow inside the assembled program is minimal; the regression signal comes from encoding, data layout, or diagnostics.

## Dependencies
Dependencies are NASM lexer/parser; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; source comments identify context: db (44,55)?-- error.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 36; byte count: 422; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
