# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfadd.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfadd.s`
Positive encoding matrix for `ldfadd` and `ldbfadd`, spanning half/single/double precision where legal and all `a/al/l` ordering suffixes. The RUN lines also verify feature-gated failure, `<unknown>` disassembly without LSFE, and round-trip re-encoding. Integration role is core MC coverage for the LSFE load-update add family; study note: BF16 variants exist only in half-width source/destination form here.
