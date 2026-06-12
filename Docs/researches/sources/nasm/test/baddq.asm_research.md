# Research: sources/nasm/test/baddq.asm

## Purpose
Expression-width regression for `dq` after a `%assign` creates a large integer expression. It verifies that NASM handles quadword data emission without truncating or misdiagnosing the preprocessor value.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%assign`, `dq`; instructions/macros invoked: none visible.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 2; byte count: 31; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
