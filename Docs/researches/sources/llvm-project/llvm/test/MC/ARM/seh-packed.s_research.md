# Research: sources/llvm-project/llvm/test/MC/ARM/seh-packed.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/seh-packed.s`
Large positive/negative matrix for fully packed Windows unwind encodings. It covers many prologue/epilogue shapes: plain pushes, frame chaining via `r11`, homed parameters, folded stack adjustments, VFP save ranges, fragments, and several intentionally non-packable patterns. This is one of the densest SEH integration tests; the main risk is that small codegen or matcher changes can alter packability and xdata layout.
