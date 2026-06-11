# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfadd.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfadd.s`
Positive encoding tests for `stfadd`/`stbfadd` and their `l` variants, spanning half/single/double precision where legal and stack/base addressing. As with the load forms, the file couples byte-accurate encoding checks with feature gating and unknown-disassembly behavior. Integration role is opcode coverage for LSFE store-update add instructions.
