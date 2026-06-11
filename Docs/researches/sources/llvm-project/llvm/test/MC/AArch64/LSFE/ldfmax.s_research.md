# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmax.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmax.s`
Positive encoding coverage for `ldfmax` and `ldbfmax`, across legal widths, stack/base-register addressing, and `a/al/l` orderings. As with other LSFE positives, it validates exact bytes plus fallback `<unknown>` disassembly when LSFE is removed. Integration role is opcode-table coverage for the floating max load-update family.
