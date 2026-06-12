# Research: sources/nasm/test/binoverflow.asm

## Purpose
Regression for bug report 3392655 covering relocation overflow handling in the flat binary backend. The macro-generated sections, alignment, and origins force large offsets that previously exposed overflow behavior.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `map`, `org`, `%macro`, `bits`, `section`, `%if`, `%endif`, `align`, `%endmacro`; instructions/macros invoked: `mov`, `br3392655`, `start%1:`, `var%1:`, `foo%1:`; sections/segments: `.text.%1`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; source comments identify context: BR 3392655: relocation overflow during bin format link.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 37; byte count: 410; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
