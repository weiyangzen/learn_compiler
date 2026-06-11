# Research: sources/llvm-project/llvm/test/MC/ARM/symbol-variants-errors.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/symbol-variants-errors.s`
Negative parser test for symbol variant syntax like `bar(got)`/`bar(plt)`. It covers an invalid variant name, a missing closing parenthesis, and illegal expression content inside the variant. This is pure expression-parser/diagnostic coverage.
