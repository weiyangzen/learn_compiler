# Research: sources/llvm-project/llvm/test/MC/AArch64/arm-mops-go-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm-mops-go-diagnostics.s`
- Purpose: negative diagnostics for FEAT_MOPS_GO `setgo*` instructions.
- Important symbols/configuration: destination and size registers must differ; `sp` and `xzr` are invalid in operand positions tested.
- Dependencies/integration: requires `+mops-go,+mte` feature context even for negative tests.
- Risks/study notes: documents semantic constraints beyond simple register-class parsing, especially the “registers must be different” rule.
