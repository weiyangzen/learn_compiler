# Research: sources/llvm-project/llvm/utils/git/requirements_linting.txt.in

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/git/requirements_linting.txt.in`
Purpose: Minimal dependency set for linting automation. Important pins are `PyGithub==1.59.1` and `doc8==2.0.0`; integration is with `code-lint-helper.py`. Study note: separate requirements isolate CI environments but can also drift from the main tool versions.
