# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm-unwind-packed.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm-unwind-packed.s`
ARM packed-unwind test using `.pdata` inline packed records instead of separate `.xdata`. It covers many combinations of return types, homed parameters, chaining, fragments, stack adjustments, and register save patterns across `func6`-`func29`. This is a dense ABI decoder corpus; the main risk is semantic drift if packed bitfield decoding changes, since every `.long` constant is hand-derived.
