# Research: sources/nasm/test/elf_visibility.asm

## Purpose
ELF symbol-visibility regression for default, hidden, protected, internal, weak, and hidden-weak declarations. It checks `global` visibility annotations and extern requirements.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `global`, `extern`, `section`; instructions/macros invoked: `nop`, `mov`, `ret`, `required`; labels/symbols: `foo`, `foo_hidden`, `foo_protected`, `foo_internal`, `foo_weak`, `foo_hidden_weak`, `foo_label`, `foo_end`; global declarations: `foo`, `foo_hidden`, `foo_protected`, `foo_internal`, `foo_weak`, `foo_hidden_weak`; external declarations: `strong_ref`, `weak_ref`, `unused_ref`, `weak_object_ref`; sections/segments: `.text`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case.

## Integration Points
Integration points are symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 30; byte count: 528; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
