# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-env-negative.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-env-negative.py`
High-level regression for invalid `env` builtin usages, such as wrapping internal builtins like `cd`, `:`, `echo`, `export`, `mkdir`, `rm`, and `not rm`. It checks exact executed-command formatting and failure diagnostics. Integration role is command classification inside `env`.
