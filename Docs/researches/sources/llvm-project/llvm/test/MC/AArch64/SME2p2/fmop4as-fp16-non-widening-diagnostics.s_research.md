# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-non-widening-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp16-non-widening-diagnostics.s`
- Purpose: negative tests for non-widening FP16 `fmop4a`/`fmop4s`.
- Key coverage: destination must be `za?.h`, source restrictions mirror the widening family, and list operands must stay in the correct low/high banks.
- Dependencies: `+sme-mop4,+sme-f16f16`.
- Risks/study notes: this complements the widening file mainly by changing the allowed ZA shape and required feature set.
