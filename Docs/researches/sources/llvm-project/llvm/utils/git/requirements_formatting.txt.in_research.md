# Research: sources/llvm-project/llvm/utils/git/requirements_formatting.txt.in

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/git/requirements_formatting.txt.in`
Purpose: Dependency set for formatting-related automation. Important pins are `black~=23.0`, `darker==1.7.2`, and `PyGithub==1.59.1`; integration is with `code-format-helper.py`. Risk/study: pin divergence from the main requirements file can create environment skew between formatting and other Git utilities.
