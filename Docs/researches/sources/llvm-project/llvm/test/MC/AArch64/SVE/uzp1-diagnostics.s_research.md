# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp1-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uzp1-diagnostics.s`
Negative diagnostics for `uzp1` on both data and predicate registers. It checks kind/width mismatches, too-few operands, invalid `z32`/`p16`, mixing data and predicate register classes, and MOVPRFX hazards; this is a strong parser regression suite for overloaded mnemonics.
