# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp64-non-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp64-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening FP64 `fmop4a`/`fmop4s`.
- Key coverage: destination tile is `za?.d`, source operands are restricted even `z?.d` low/high banks, and invalid `.s`/`.d` crossovers are rejected.
- Dependencies: `+sme-mop4,+sme-f64f64`.
- Risks/study notes: unlike smaller widths, this file also shows valid tile range expands to `za0`-`za7` for `.d`.
