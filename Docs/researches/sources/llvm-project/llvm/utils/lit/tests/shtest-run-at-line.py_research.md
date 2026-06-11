# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-run-at-line.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-run-at-line.py`
Regression that `-a/-v/-vv` output makes failing RUN line numbers obvious. It compares external-shell stderr traces and internal-shell stdout traces across basic failures, empty RUN lines, continuations, and newline-injected substitutions. Integration role is diagnostic usability and location tracking.
