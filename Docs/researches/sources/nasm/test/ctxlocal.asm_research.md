# Research: sources/nasm/test/ctxlocal.asm

## Purpose
Context-local label regression using `%push`, `%pop`, `%$...` labels, globals, and externs. It verifies label lookup across nested assembler contexts.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 64-bit; directives/pseudo-ops: `bits`, `extern`, `%push`, `%$mordor:`, `%pop`, `global`; instructions/macros invoked: `ret`, `jz`, `jo`, `hlt`, `nop`; labels/symbols: `here`, `.there`, `everywhere`, `tjosan`; global declarations: `everywhere`; external declarations: `everywhere`, `tjosan`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; source comments identify context: Test of context-local labels.

## Integration Points
Integration points are symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 25; byte count: 254; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
