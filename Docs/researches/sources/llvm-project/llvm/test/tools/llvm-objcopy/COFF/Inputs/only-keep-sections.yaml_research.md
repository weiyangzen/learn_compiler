# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/only-keep-sections.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/only-keep-sections.yaml`
Purpose: synthetic COFF/PE image for section-retention tests. Important symbols/configuration: mix of code, data, discardable debug, reloc, and unflagged sections, plus symbols pointing into kept and discarded debug sections. Dependencies/integration: used to verify `llvm-objcopy --only-keep-section(s)` style logic updates sections and symbols coherently. Risks/study notes: discardable vs nondiscardable debug sections are intentionally contrasted.
