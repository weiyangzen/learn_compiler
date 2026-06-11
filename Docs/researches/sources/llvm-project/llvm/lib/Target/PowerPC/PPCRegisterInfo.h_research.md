# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.h

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.h`
- Purpose: Public interface for the PowerPC register-info implementation plus a CR-bit helper.
- Key symbols: inline `getCRFromCRBit()` maps `CRx{LT,GT,EQ,UN}` to `CRx`; class `PPCRegisterInfo` exposes frame-index elimination, spill pseudo lowering, base-register support, allocation hints, and mask queries.
- Dependencies: Generated `PPCGenRegisterInfo.inc`, `PPCMCTargetDesc`, `DenseMap`, and many LLVM codegen types via forward declarations/inherited signatures.
- Integration role: Declares the contract implemented in `PPCRegisterInfo.cpp` and used across the PPC backend.
- Risks/study notes: `getCRFromCRBit()` hardcodes all 32 bit registers; any CR naming/schema change must update both this helper and users like peephole/reduction passes.
