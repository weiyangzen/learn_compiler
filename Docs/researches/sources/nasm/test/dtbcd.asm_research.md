# Research: sources/nasm/test/dtbcd.asm

## Purpose
Nested `%rep` macro for packed BCD generation. It documents and tests an older macro implementation of `dt` packed decimal constants using string manipulation and rotation.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%macro`, `%push`, `%rep`, `%defstr`, `%substr`, `%if`, `%xdefine`, `%elif`, `%else`, `%endif`, `%strlen`, `%assign`, `%warning`, `%exitrep`, `db`, `%error`; instructions/macros invoked: `dtbcd`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; source comments identify context: This is a macro to generate packed BCD constants., It is obsoleted by "dt" with a packed BCD value with a "p", suffix, but it is included here as a rest of nested %rep..

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 72; byte count: 1660; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
