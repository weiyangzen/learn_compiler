# Research: sources/llvm-project/llvm/utils/lint/common_lint.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lint/common_lint.py`
Provides shared lint helpers `VerifyLineLength`, `VerifyTabs`, `VerifyTrailingWhitespace`, `BaseLint`, and `RunLintOverAllFiles`. Role is the common foundation for simple LLVM style checkers. Risk/study: `VerifyTabs` only matches tabs at line start because it uses `re.match`, files are opened without context managers, and `BaseLint.RunOnFile` is a stub without `self`.
