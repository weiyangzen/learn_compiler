# Research: sources/nasm/test/coffalign.asm

## Purpose
COFF section-alignment regression with code and data labels in multiple sections. It checks how `section`, `align`, data bytes, and simple procedures produce relocatable layout.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `section`, `db`; instructions/macros invoked: `nop`, `ret`; labels/symbols: `foo`, `bar`, `baz`; sections/segments: `.text`, `.data`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are it integrates as a focused assembler parser/encoder fixture in the NASM test corpus.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 17; byte count: 141; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
