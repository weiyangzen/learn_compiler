# Research: sources/llvm-project/llvm/test/MC/ARM/thumb_set-diagnostics.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb_set-diagnostics.s`
Purpose: negative tests for `.thumb_set` syntax, redefinition rules, and cyclic symbol dependencies. The split-file setup creates three independent source snippets (`a.s`, `redef.s`, `cycle.s`) to isolate parser errors and symbol-resolution errors. Risk: diagnostic column positions and multi-note chains are asserted precisely.
