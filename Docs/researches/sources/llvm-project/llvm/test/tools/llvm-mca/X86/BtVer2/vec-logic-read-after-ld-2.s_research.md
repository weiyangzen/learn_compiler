# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/vec-logic-read-after-ld-2.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/vec-logic-read-after-ld-2.s`
- Purpose: 256-bit counterpart to the previous file, checking the same dependency pattern for YMM ops.
- Important configuration: same single-iteration/timeline focus, but both `vaddps` and memory `vandps` are expected as two uops with throughput 2.0, and total uops rise from 2 to 4.
- Dependencies and integration: guards BtVer2 AVX-width scaling in the scheduler model, especially the wider-op decomposition and its effect on total cycles/IPC.
- Risks: sensitive to any future decision to model 256-bit ops differently from the current doubled-uop scheme.
- Study notes: the contrast with the XMM test is the real value here. Same dependency shape, different width-driven uop count and throughput, so the pair documents how BtVer2’s model scales vector logic from 128 to 256 bits.
