# Research: sources/llvm-project/llvm/utils/git/code-lint-helper.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/git/code-lint-helper.py`
Purpose: PR-oriented linter runner for `clang-tidy-diff` and `doc8`, again with GitHub comment synthesis. Important pieces are `LintArgs`, `LintHelper`, `ClangTidyLintHelper`, `Doc8LintHelper`, and `ALL_LINTERS`; integration is with Git diffs, `clang-tools-extra/clang-tidy/tool/clang-tidy-diff.py`, `doc8`, and PyGithub. Risks: the clang-tidy path filter is intentionally narrow to `clang-tools-extra/clang-tidy/`, empty-output failures are hard to distinguish from success, and comment updates are prepared locally rather than posted directly here.
