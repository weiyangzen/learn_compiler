# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-max-min.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-max-min.s`
Purpose: validates elementwise max/min families for signed, unsigned, FP, and “number” (`fmaxnm/fminnm`) semantics. Important symbols are the type/arrangement grids and the distinction between IEEE-style `fmax/fmin` and NaN-suppressing `fmaxnm/fminnm`; config again uses `+fullfp16` for half forms. Integration role is core NEON arithmetic encoding coverage; risk is no diagnostics for illegal type mixes and no pairwise/scalar overlap. Study note: the file is a compact map of how signedness and FP semantic variants occupy adjacent encoding space.
