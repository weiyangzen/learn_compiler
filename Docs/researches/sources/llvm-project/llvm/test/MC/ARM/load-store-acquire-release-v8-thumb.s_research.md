# Research: sources/llvm-project/llvm/test/MC/ARM/load-store-acquire-release-v8-thumb.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/load-store-acquire-release-v8-thumb.s`
Purpose: positive Thumbv8 acquire/release load-store instruction coverage plus negative gating on Thumbv7. Important symbols are `ldaex*`, `stlex*`, GNU alias forms for `*d`, and plain `lda/ldab/ldah/stl/stlb/stlh`; configuration compares `thumbv8` to `thumbv7`. Integration role is parser/encoder support for ARMv8 atomic acquire-release instructions in Thumb.
