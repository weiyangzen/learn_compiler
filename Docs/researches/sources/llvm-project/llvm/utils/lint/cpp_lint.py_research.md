# Research: sources/llvm-project/llvm/utils/lint/cpp_lint.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lint/cpp_lint.py`
Implements `VerifyIncludes`, `CppLint`, and `CppLintMain` for simple C++ style checks: header ordering, disallowing `<iostream>`, line length, tabs, trailing whitespace. Role is a lightweight LLVM coding-standards linter. Risk/study: include checking is intentionally incomplete per TODOs and only really enforces `Config/*` and system-header ordering.
