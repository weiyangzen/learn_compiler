# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mla-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mla-diagnostics.s`
Purpose: extensive negative diagnostics for SME FP8 matrix multiply-accumulate into ZA. Important mnemonics are `fmlal` and `fmlall`; error coverage includes malformed ZA slice ranges like `0:1`/`4:7`, illegal selector registers, bad source grouping counts, restricted vector source ranges, wrong ZA suffixes, and lane bounds `[0,15]`. Dependencies/integration: `llvm-mc -mattr=+sme-f8f16,+sme-f8f32`. Risks/study notes: this is the most detailed specification in the prompt for ZA slice syntax and should be read alongside `FP8_SME2/dot-diagnostics.s` for the shared operand model.
