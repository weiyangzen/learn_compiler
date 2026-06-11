# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfminnm.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfminnm.s`
Positive encoding table for `stfminnm`/`stbfminnm` and their `l` variants. This closes out the LSFE store family with exact bytes, feature gating, and unknown-disassembly checks. Study note: comparing this file to `stfmaxnm.s` is the quickest way to isolate opcode-field differences for the two NaN-aware store families.
