# Research: sources/llvm-project/llvm/test/MC/MachO/reloc-pcrel.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/reloc-pcrel.s`
Purpose: broad 32-bit PC-relative relocation test for calls to local labels, non-local local definitions, undefined externals, and one section-difference expression. Important symbols are `_a`, `_b`, `_c`, `_d`, `L0`, `L1`; the checks show when calls resolve directly, use `VANILLA`, or require `LOCAL_SECTDIFF/PAIR`. Study note: this is the 32-bit counterpart to larger x86_64 relocation suites.
