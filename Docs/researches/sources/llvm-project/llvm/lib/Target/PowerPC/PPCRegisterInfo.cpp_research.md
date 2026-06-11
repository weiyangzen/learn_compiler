# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.cpp

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.cpp`
- Purpose: Main PowerPC `TargetRegisterInfo` implementation covering register classes, reserved regs, call-preserved masks, frame-index elimination, scavenging needs, and lowering of many PPC-specific spill/restore pseudos.
- Key symbols/config: `PPCRegisterInfo`; command-line opts such as `ppc-use-base-pointer`, `ppc-enable-gpr-to-vsr-spills`, `ppc-max-crbit-spill-dist`; `ImmToIdxMap` translating immediate-form ops to indexed forms.
- Register/ABI policy: `getCalleeSavedRegs()`, `getCallPreservedMask()`, `getReservedRegs()`, `getRegPressureLimit()`, and `getLargestLegalSuperClass()` encode large amounts of ABI-, ISA-, and feature-specific behavior for AIX/SVR4, 32/64-bit, Altivec/VSX/MMA, paired vector memops, and PC-relative calls.
- Frame/lowering logic: `eliminateFrameIndex()` is the central dispatcher. It lowers pseudos such as `DYNALLOC`, `SPILL_CR`, `SPILL_CRBIT`, `SPILL_ACC/UACC`, `SPILL_WACC`, `SPILL_DMR[P]`, `SPILL_QUADWORD`, may rewrite `LXVP/STXVP` to prefixed forms, and falls back to indexed-form address materialization when offsets do not fit.
- Spill/restore details: CR/CR-bit lowering uses `MFOCRF/MTOCRF`, `SETB/SETNBC`, and bit rotates; MMA/DMR lowering uses `XXMTACC/XXMFACC`, `DMXXEXTFDMR512`, `DMXXINSTDMR512`, `LXVP/STXVP`, with explicit endianness-sensitive slot layout.
- Allocation hints: `getRegAllocationHints()` steers related `ACC`/`UACC`/`VSRp` values toward physically corresponding registers, reducing invalid or expensive cross-representation copies.
- Dependencies: `PPCFrameLowering`, `PPCMachineFunctionInfo`, `PPCInstrInfo`, `PPCSubtarget`, `VirtRegMap`, `RegisterScavenging`, machine frame APIs, and generated register info.
- Integration role: This is the core backend bridge from abstract frame/register semantics to real PPC register usage and machine instructions.
- Risks/study notes: This file is ABI-dense and subregister/endianness-sensitive. Offset legality and indexed-form rewriting depend on opcode-specific alignment rules. Pseudo lowering often assumes specific register encodings (`ACC0` arithmetic, CR-bit numbering), so future register-file changes must be audited here first.
