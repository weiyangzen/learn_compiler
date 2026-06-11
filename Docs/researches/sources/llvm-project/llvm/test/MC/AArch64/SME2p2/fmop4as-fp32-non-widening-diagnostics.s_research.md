# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp32-non-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp32-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening FP32 `fmop4a`/`fmop4s`.
- Key coverage: validates `za?.s` destination range, restricted even `z?.s` source banks, exact 2-vector lists, and rejection of malformed or wrong-width operands.
- Dependencies: `+sme-mop4`.
- Risks/study notes: this is one of the clearer files for seeing the generic MOP4 vector-list rules without extra feature qualifiers.
