# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/debug-inlined-functions.cc

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/debug-inlined-functions.cc`
Purpose: source used to generate inline-debug-info assembly: `bar` computes `sum` and `mul`, `foo` calls `bar`. Important symbols are local variables `sum`, `mul`, `result` and the callsite `bar(a, b)` that becomes inlined under optimization. Integration role is as semantic source for `--debug-inlined-funcs` and combined debug-var overlays.
