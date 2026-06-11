# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/external_shell/write-control-chars.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/external_shell/write-control-chars.py`
Prints ANSI escape/control characters and exits with status 1. It is used to verify output escaping/sanitization in failure reports and XUnit output. Dependency is only `sys`; the `from __future__` import keeps Py2-era compatibility semantics in old branches.
