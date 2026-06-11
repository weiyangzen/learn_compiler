# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sudot.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sudot.s`
Purpose: positive coverage for `sudot` across `vgx2`/`vgx4`, grouped byte-vector lists, plain vector third operands, and indexed-lane third operands.
Important symbols/configuration: alias normalization again prints omitted `vgx*` explicitly; lane-indexed forms use `z?.b[n]`, and wrapped register groups such as `{z31.b - z2.b}` are intentionally tested.
Dependencies/integration: exercises ZA destination parsing, grouped source lists, restricted register classes, encoder/decoder, and instruction-printer normalization.
Risks/study notes: this is the primary reference for how dot-product lane forms and plain-vector forms differ in encoding while sharing the same ZA select syntax.
