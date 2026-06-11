# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmul-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmul-diagnostics.s`
- Purpose: negative tests for SME2.2 multi-vector `fmul`.
- Key coverage: rejects mismatched element widths across destination/source operands, non-consecutive or wrongly aligned vector lists, invalid 2-reg vs 4-reg list sizes, and restricted scalar third operands outside `z0..z15`.
- Dependencies: `+sme2p2`.
- Risks/study notes: this file documents two different structural families: list/list/scalar and list/list/list, each in 2-register and 4-register variants.
