# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bound-check.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bound-check.s`
LoongArch64-only encoding test for boundary-check loads/stores over byte/half/word/dword sizes. Important forms are `ldgt.*`, `ldle.*`, `stgt.*`, and `stle.*`; it integrates as coverage for this special memory-protection sub-ISA. Risk is low.
