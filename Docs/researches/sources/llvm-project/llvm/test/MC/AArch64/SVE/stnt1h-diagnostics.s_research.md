# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1h-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1h-diagnostics.s`
Negative regression for `stnt1h`, validating VL offset range `[-8,7]`, source width `.h` only, restricted predicates, singleton list syntax, and `movprfx` incompatibility on the `lsl #1` address form. Compared with `stnt1b/d/w`, this is the halfword-specific width gate.
