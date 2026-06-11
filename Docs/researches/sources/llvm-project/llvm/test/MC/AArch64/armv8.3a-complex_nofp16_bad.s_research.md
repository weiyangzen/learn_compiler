# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_nofp16_bad.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_nofp16_bad.s`
- Purpose: negative test proving half-precision complex instructions require `fullfp16` even when `complxnum` is enabled.
- Important symbols/configuration: every `4h/8h` vector or `h` by-element form must fail with `instruction requires: fullfp16`.
- Dependencies: feature gating split between `complxnum` and `fullfp16`.
- Integration role: protects against overbroad enablement of half-precision FCMA instructions.
- Risks: repetitive by design; only message text is asserted.
- Study notes: this file complements `complex_nofp16.s` by making the boundary explicit.
