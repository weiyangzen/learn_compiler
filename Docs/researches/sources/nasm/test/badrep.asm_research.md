# Research: sources/nasm/test/badrep.asm

## Purpose
Preprocessor robustness coverage for nested `%rep` and macro expansion edge cases. The macro calls intentionally combine loops, macro parameters, and incomplete repetition bodies to stress termination and error handling.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%macro`, `%rep`, `%endrep`, `%endmacro`; instructions/macros invoked: `mmac3`, `mmac6`, `mmac`, `mmac2`, `mmac4`, `nop`, `mmac5`, `mmac7`, `mmac8`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings.

## Test/Build Signals
line count: 66; byte count: 513; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
