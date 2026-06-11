# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxp-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxp-diagnostics.s`
Purpose: negative tests for pairwise `fmaxp`, covering destination aliasing, element width mismatches, invalid predicate mode, and restricted predicate range. Integration role is semantic validation parity with related pairwise FP ops. Risk is mostly maintenance duplication across the family. Study note: use it to see which rules are shared across `faddp/fmaxp/fminp/...` and which are opcode-specific.
