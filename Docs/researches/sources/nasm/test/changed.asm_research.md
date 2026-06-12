# Research: sources/nasm/test/changed.asm

## Purpose
Compatibility demonstration of syntax and semantic differences between historical NASM versions. It covers macros, labels, instruction aliases, structure syntax, local labels, and expression behavior.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `times`, `dq`, `%macro`, `%1:`, `%{1}x:`, `%endmacro`, `%if`, `%elif`, `%endif`, `%ifdef`, `%assign`, `dd`, `%define`, `struc`, `endstruc`, `%rep`; instructions/macros invoked: `pshufw`, `jmp`, `pinsrw`, `nop`, `push`, `pop`, `int01`, `shr`, `xxx`, `testelse`; labels/symbols: `next`, `prior`, `.1`, `here`, `forwardref`, `.local`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; source comments identify context: This file demonstrates many of the differences between NASM version X and NASM, version 0.97, changed.asm is copyright (C) 1998 John S. Fine.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 383; byte count: 10698; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
