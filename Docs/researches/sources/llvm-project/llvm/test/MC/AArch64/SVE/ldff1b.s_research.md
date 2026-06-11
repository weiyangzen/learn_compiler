# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1b.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1b.s`
Positive SVE-only coverage for `ldff1b`; plain AArch64 and `+sme` must reject it. Visible legal shapes include base `sp`, explicit `xzr` aliases folding back to `[sp]`, scalar+scalar byte-index addressing for `.h/.s/.d`, scalar+vector `uxtw`/`sxtw` forms, and vector+immediate `#31`; the risk is confusion with the similarly named non-first-fault `ld1b` family.
