# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/i386-obj.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/i386-obj.yaml`
Purpose: rich 32-bit COFF object fixture with code/data/bss/debug sections, relocations, section symbols, externals, and `@feat.00`. Important symbols/configuration: `.text` relocations to `_x`, `___main`, `_f`; DWARF sections with many section-relative relocations; `.llvm_addrsig`; section-definition aux records. Dependencies/integration: high-value general-purpose input for symbol/section/relocation rewriting tests in `llvm-objcopy`. Risks/study notes: dense enough that many transformations can break cross-section relocation references.
