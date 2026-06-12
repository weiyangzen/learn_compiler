# Research: sources/yasm/modules/objfmts/elf/tests/curpos-err.asm

## Purpose
This fixture is the negative version of the ELF current-position expression test. It includes legal and illegal uses of `$` across sections to verify diagnostics for expressions that are too complex or invalid for ELF relocation.

## Important APIs/Data Structures
The file declares global `bar` and `foo`, defines sections `.bar`, `.data`, and `.text`, and uses `dd` expressions involving `foo-$`, `baz-$`, `$-foo`, `$-baz`, combined cross-section terms, and instruction operands like `[foo-$]`.

## Control Flow
Assembly flow switches sections and emits data/instructions. The significant control path is assembler expression analysis: some current-position forms can be represented with relocations, while others should produce errors.

## Dependencies
The test depends on ELF expression relocation rules in `elf_objfmt_output_value()`, current-position handling, section-local and cross-section symbol resolution, and expected errwarn fixtures.

## Integration Points
It complements `curpos.asm` by retaining illegal expressions that the positive test comments out. It is included in the generic ELF tests through `tests/Makefile.inc`.

## Risks
Current-position expressions are easy to over-simplify incorrectly. Accepting `$-foo` or multiple cross-section terms where ELF cannot encode them would produce bad objects; rejecting legal mixed expressions would regress compatibility.

## Test/Build Signals
The expected signal is failure or warnings matching `curpos-err.errwarn` while running the generic ELF test harness. Object bytes are not the primary signal for this negative fixture.
