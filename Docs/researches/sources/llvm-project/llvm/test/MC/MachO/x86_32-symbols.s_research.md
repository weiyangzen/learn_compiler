# Research: sources/llvm-project/llvm/test/MC/MachO/x86_32-symbols.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/x86_32-symbols.s`
Purpose: checks symbol section assignment across the same broad set of i386 Mach-O shorthand sections. Important symbols/configuration: local labels `D0` through `D39` survive with expected section indices, while the test indirectly shows several string-related shorthands coalesce into `__cstring` or `__selector_strs`. Integration role: complements the section-shape test by covering symbol-table side effects; risk is symbol loss, wrong section index, or directive remapping drift.
