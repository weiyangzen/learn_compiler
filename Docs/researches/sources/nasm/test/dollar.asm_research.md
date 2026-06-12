# Research: sources/nasm/test/dollar.asm

## Purpose
Dollar-prefixed symbol regression in ELF64 output. It validates ordinary labels beginning with `$`, current-location arithmetic, macro-generated labels, and exported `_start` code.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `dollarhex`, `section`, `global`, `%macro`, `%assign`, `%endmacro`; instructions/macros invoked: `nop`, `diff`, `mov`; labels/symbols: `_start`, `$foo`, `$$foo`, `$$$foo`, `$3`; global declarations: `$foo`, `$$foo`, `$$$foo`, `$3`; sections/segments: `$$$bar`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 37; byte count: 398; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
