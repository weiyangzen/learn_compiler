# Research: sources/llvm-project/llvm/test/MC/AsmParser/directive_ds.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/directive_ds.s`
Tests reserve-space directives `.ds*` mapping to `.zero`, including width-dependent expansion and negative-count warnings. Study note: `.ds.x` is accepted here as a 12-byte zero-fill flavor.
