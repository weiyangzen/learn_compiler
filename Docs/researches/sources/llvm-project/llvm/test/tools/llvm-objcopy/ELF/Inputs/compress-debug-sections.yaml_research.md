# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/Inputs/compress-debug-sections.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/Inputs/compress-debug-sections.yaml`
Purpose: ELF fixture for compression/decompression tests. Important symbols/configuration: mix of `.debug_*`, non-debug, relocation section `.rela.debug_foo`, COMDAT `.group` membership, and allocatable `.debug_alloc`. Dependencies/integration: used to test which sections are eligible for debug compression and how related relocation/group sections are handled. Risks/study notes: allocatable debug and grouped debug sections are intentional edge cases.
