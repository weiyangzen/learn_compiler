# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffrs-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffrs-diagnostics.s`
Negative coverage for `rdffrs`; it proves there is no unpredicated form and that only `.b` predicate destinations are accepted in the predicated syntax. Integration role is to keep assembler syntax separation between `rdffr` and `rdffrs` stable.
