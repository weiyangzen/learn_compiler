# Research: sources/llvm-project/llvm/test/MC/AArch64/inline-asm-modifiers.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/inline-asm-modifiers.s`
Purpose: verifies lowering of Clang-style inline-asm modifiers into AArch64 relocations and register-class substitutions. Key areas are modifier groups `L/G/A`, width/class modifiers (`w/x`, `b/h/s/d/q`, `c`), and TLS/GOT/data symbol setups; integration spans front-end generated asm patterns to MC relocations, with risk in modifier-to-relocation mapping.
