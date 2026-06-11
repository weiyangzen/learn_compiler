# Research: sources/llvm-project/llvm/utils/lint/generic_lint.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lint/generic_lint.py`
Defines `GenericCodeLint` and `GenericCodeLintMain` for generic line-length/trailing-whitespace checks. Risk/study: `RunOnFile` forgets to return collected lint, and the main function ignores results entirely, so this script as written appears non-functional.
