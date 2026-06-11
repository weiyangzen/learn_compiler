# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-crash.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-crash.s`
Purpose: regression test for a Darwin linker crash workaround in literal pointer sections. `Lbar` in `__TEXT,__cstring` is referenced from `__foo,__bar,literal_pointers`, and the test insists on an external `ARM64_RELOC_UNSIGNED` against symbol `Lbar`. Risk: removing this apparently-redundant external relocation may re-trigger old `ld64` crashes.
