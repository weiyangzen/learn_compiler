# Research: sources/llvm-project/llvm/test/MC/ARM/arm-trustzone.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-trustzone.s`
Purpose: A32 counterpart to the Thumb TrustZone test, including legacy `smi` spelling as an alias for `smc`. Important config: `armv7-apple-darwin` and `armv6kz`, `-mattr=trustzone`, `_func`, and `smceq`; integration role: checks both modern feature gating and backward-compatible mnemonic canonicalization; risk/study note: `NOTZ-NOT` confirms disabled-feature paths suppress the decoded instruction text.
