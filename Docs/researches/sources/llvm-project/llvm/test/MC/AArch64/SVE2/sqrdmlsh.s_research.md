# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlsh.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmlsh.s`
Positive regression for legal `sqrdmlsh` encodings in full-vector and indexed-lane forms. It cross-checks assembly, encoding, and disassembly behavior and is most useful when compared byte-for-byte with `sqrdmlah.s`.
