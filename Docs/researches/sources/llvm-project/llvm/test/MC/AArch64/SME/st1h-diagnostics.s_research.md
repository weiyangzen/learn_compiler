# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1h-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1h-diagnostics.s`
Diagnostic companion for `st1h`, same structure as `st1d-diagnostics.s` but with halfword-specific constraints. Important differences are legal tiles `za[0-1]{h|v}.h`, selector offset range `[0,7]`, and indexed memory requiring `lsl #1`. Integration role is width-specific parser validation; main risk is duplicated rule coverage across store-width variants, so changes to shared diagnostics can require coordinated edits.
