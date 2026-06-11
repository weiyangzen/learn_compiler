# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmaxnm.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmaxnm.s`
Positive encoding table for `ldfmaxnm` and `ldbfmaxnm`, again spanning stack/base addresses and `a/al/l` orderings. The exact encodings are the important binary-tooling artifact here, since the textual mnemonic differs from `ldfmax` by only one semantic bit. Risk is opcode collisions or mistaken reuse of the non-`nm` encodings.
