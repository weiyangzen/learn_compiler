# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/Inputs/ihex-elf-segments.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/Inputs/ihex-elf-segments.yaml`
Purpose: IHex fixture where emitted addresses should come from physical addresses because all alloc sections belong to a single `PT_LOAD`. Important symbols/configuration: executable entry at `0x100000`, load segment `PAddr=0x100000`, same section pattern as section-based fixture, and nonalloc `.nonalloc` excluded. Dependencies/integration: tests segment-based rather than section-virtual-address-based IHex generation. Risks/study notes: comments explicitly call out `ExtendedAddr` record expectations.
