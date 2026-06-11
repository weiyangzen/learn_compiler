# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmin.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmin.s`
Positive MC regression for `ldfmin` and `ldbfmin`, covering all supported widths and `a/al/l` suffixes with exact bytes. The file also exercises `sp` addressing to ensure base-register encoding isn’t limited to general X registers. Integration role is encode/decode coverage for the LSFE min family.
