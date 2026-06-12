# Research: sources/yasm/modules/objfmts/elf/tests/curpos.asm

## Purpose
This positive fixture tests ELF current-position expressions that should assemble successfully across multiple sections.

## Important APIs/Data Structures
It declares globals `bar` and `foo`, defines sections `.bar`, `.data`, and `.text`, and emits `dd` expressions using `foo-$`, `baz-$`, `baz-$`, `$-baz`, constants added to current-position terms, and legal combined local/cross-segment forms. Illegal forms are present as comments.

## Control Flow
The file switches sections, emits relocatable data expressions, and emits text instructions using `foo-$`. Runtime behavior is irrelevant; assembler expression classification is the test target.

## Dependencies
The fixture depends on section switching, symbol visibility, current-position relative expression handling, relocation generation, and instruction/data bytecode output.

## Integration Points
It exercises `elf_objfmt_output_value()` paths for PC-relative offsets, section-local symbol rewriting, and absolute addend calculation. It is registered in the generic ELF test makefile and paired conceptually with `curpos-err.asm`.

## Risks
The commented-out expressions mark known invalid cases. A change that treats the positive combined expressions as too complex would break valid ELF output; a change that allows the commented invalid forms would reduce diagnostic coverage in the negative test.

## Test/Build Signals
The expected output is `curpos.hex` in the generic ELF test suite. A pass confirms accepted current-position expressions produce stable relocation/addend bytes.
