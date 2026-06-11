# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmax.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmax.s`
Positive encoding matrix for `stfmax`/`stbfmax` and `*l` variants, covering legal widths and `[xN]`/`[sp]` bases. The file’s integration role is straightforward MC regression for the store max family. Risk is confusion with the closely adjacent `stfmaxnm` encodings.
