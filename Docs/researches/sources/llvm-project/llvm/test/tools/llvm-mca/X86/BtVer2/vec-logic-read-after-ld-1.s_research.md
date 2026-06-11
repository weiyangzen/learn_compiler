# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/vec-logic-read-after-ld-1.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/vec-logic-read-after-ld-1.s`
- Purpose: checks a 128-bit vector dependency chain where `vaddps` produces an XMM input consumed by a memory `vandps`.
- Important configuration: `-iterations=1 -timeline -resource-pressure=false`; only instruction metrics and timeline are asserted, not per-port accounting.
- Dependencies and integration: validates BtVer2 dependency tracking for vector ALU output feeding a vector logical op that also performs a load.
- Risks: small but brittle timeline test; disabling resource-pressure checks narrows focus but means port-allocation regressions would not be caught here.
- Study notes: both instructions are single-uop at XMM width, making this the compact baseline for the 256-bit version.
