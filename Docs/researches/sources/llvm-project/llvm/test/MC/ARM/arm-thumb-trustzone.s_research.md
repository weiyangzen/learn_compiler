# Research: sources/llvm-project/llvm/test/MC/ARM/arm-thumb-trustzone.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-thumb-trustzone.s`
Purpose: verifies Thumb `smc` acceptance only when TrustZone is enabled. Important symbols/config: unified syntax, `_func`, `thumbv7-apple-darwin`, `-mattr=trustzone` vs `-mattr=-trustzone`, and conditional form `smceq`; integration role: feature-bit gating for TrustZone hint/system instructions in Thumb encoding; study note: the `it eq` line shows predicated Thumb sequencing around feature-gated instructions.
