# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addva-u32.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addva-u32.s`
Positive encoding suite for `addva` on `.s` tiles under plain `+sme`. The cases span many register/predicate combinations, providing good bitfield coverage without changing mnemonic shape. Integration role is MC regression for the 32-bit vertical accumulate form; risk is accidental aliasing with `addha`.
