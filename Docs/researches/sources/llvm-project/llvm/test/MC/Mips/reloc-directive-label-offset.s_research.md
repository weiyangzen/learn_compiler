# Research: sources/llvm-project/llvm/test/MC/Mips/reloc-directive-label-offset.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive-label-offset.s`
Covers `.reloc` offsets expressed through local numeric labels (`1b`, `1f`, `2f`, `3f`) across O32/N32/N64. Important symbols are the temporary labels printed as `$tmpN`/`.LtmpN`, and the expected relocation-table ordering/addend differences per ABI; integration-wise this checks that label-based offsets normalize correctly into reloc entries, with N64 using triplet relocation encodings.
