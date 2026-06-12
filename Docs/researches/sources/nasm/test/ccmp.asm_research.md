# Research: sources/nasm/test/ccmp.asm

## Purpose
Conditional-compare and preprocessor comparison stress test. It builds many macro-generated cases with `%rep`, `%assign`, token pasting, and byte markers to exercise expression equality behavior.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 64-bit; directives/pseudo-ops: `bits`, `%macro`, `%1`, `%endmacro`, `%assign`, `%rep`, `%endrep`, `db`; instructions/macros invoked: `cxdfv`, `mkequ`, `cxx`, `c`, `nop`, `dfv%1`, `mov`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 112; byte count: 1387; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
