# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bics-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bics-diagnostics.s`
Negative validator for `bics` predicate forms, enforcing `.b`-typed predicate registers and rejecting merging predication. This is narrow but important because the flag-setting predicate variant has a smaller legal syntax space than plain `bic`.
