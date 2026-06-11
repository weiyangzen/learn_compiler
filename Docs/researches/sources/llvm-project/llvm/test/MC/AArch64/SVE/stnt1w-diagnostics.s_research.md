# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1w-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1w-diagnostics.s`
Negative diagnostics for `stnt1w`, covering VL bounds `[-8,7]`, source type `.s` only, predicate restrictions, singleton list syntax, and `movprfx` rejection on the `lsl #2` offset form. Study note: the repeated invalid `p0/z` and `p0/m` cases show this instruction expects a plain predicate register, not predication suffixes.
