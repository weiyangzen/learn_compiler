# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvt-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvt-diagnostics.s`
Negative coverage for FP8 conversion instructions `f1cvt`, `f2cvt`, `bf1cvt`, `bf2cvt`, and their `*lt` variants. The file establishes the legal width pattern `z?.h <- z?.b` and rejects bad widths and out-of-range Z registers under both `+sve2,+fp8` and `+sme2,+fp8`. Integration role is operand typing for the unary conversion family; study note: the diagnostics clearly separate width mismatches from generic operand failures.
