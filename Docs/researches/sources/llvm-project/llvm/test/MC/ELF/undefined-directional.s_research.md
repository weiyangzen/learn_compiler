# Research: sources/llvm-project/llvm/test/MC/ELF/undefined-directional.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/undefined-directional.s`
Purpose: verifies diagnostics for unresolved directional labels (`1b`, `1f`, `2f`) and that `#line` directives rewrite reported filenames/line numbers. Integration role is parser symbol-resolution plus user-facing diagnostics.
