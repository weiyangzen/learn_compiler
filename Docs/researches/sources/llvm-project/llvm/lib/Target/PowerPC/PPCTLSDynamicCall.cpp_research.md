# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCTLSDynamicCall.cpp

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTLSDynamicCall.cpp`
- Purpose: late machine pass that expands pseudo TLS dynamic-access instructions into explicit call sequences, mainly to force `r3`/`x3` conventions and preserve CSE opportunities until late.
- Important symbols/config: `processBlock` recognizes several TLS pseudos (`ADDItlsgdLADDR*`, `ADDItlsldLADDR*`, AIX `TLSGDAIX*`, `TLSLDAIX*`, `GETtlsTpointer32AIX`, PC-relative `PADDI8pc`); inserts optional `ADJCALLSTACKDOWN/UP` fences, emits copies into ABI-fixed argument/result regs, and removes the original pseudo.
- Dependencies/integration: depends on `PPCInstrInfo`, `PPCSubtarget`, target opcodes/flags, `LiveIntervals`, and `SlotIndexes`; run from `PPCTargetMachine` pre-regalloc when PIC is enabled.
- Risks/study notes: lots of ABI-specific branching and legacy linker/compiler workarounds, especially AIX TOC/TLS ordering logic; modifying opcode forms here requires preserving register conventions and fence behavior or machine verifier/prologue scheduling failures can reappear.
