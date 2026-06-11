# Research: sources/llvm-project/llvm/test/MC/ARM/inst-directive-it-vpt.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive-it-vpt.s`
Purpose: checks that raw `.inst.n/.inst.w` inside IT or VPT context do not corrupt following instruction parsing/printing. Important symbols are `it eq`, `vpst`, `ite eq`, raw encodings for `addeq` and `vaddt.i32`, and subsequent real instructions. Integration role is context tracking around opaque raw instruction emission; risk is stale predicate state leaking across `.inst`.
