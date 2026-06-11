# Research: sources/llvm-project/llvm/test/MC/X86/pad-for-align-debug.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/pad-for-align-debug.s`
Purpose: demonstrates that `-x86-pad-for-align=true` currently makes codegen differ based solely on presence of debug locations. Important config: compares `Inputs/pad-align-with-debug.s` and `...without-debug.s` under padded and default modes, with long instruction-stream checks. Integration role: regression documentation around alignment padding heuristics; risk is non-deterministic binaries tied to `.loc` metadata, which the comments call out as undesirable.
