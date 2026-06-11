# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvt.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfcvt.s`
Positive encoding coverage for `bfcvt z?.h, p?/m, z?.s` with `+sve,+bf16` or `+sme,+bf16`, including legal movprfx sequences before the conversion. The repeated pattern around movprfx is the key integration note: the instruction is allowed after both predicated same-size and unpredicated prefixing in this tested form.
