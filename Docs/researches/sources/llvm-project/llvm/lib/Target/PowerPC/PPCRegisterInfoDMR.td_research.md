# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfoDMR.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfoDMR.td`
- Purpose: TableGen extension defining Dense Math Register (DMR) hierarchy and operand classes.
- Key symbols: subregs `sub_dmrrow0`, `sub_wacc_lo`, `sub_dmr0`; registers `DMRROW*`, `DMRROWp*`, `WACC*`, `WACC_HI*`, `DMR*`, `DMRp*`; classes `DMRROWRC`, `DMRRC`, `DMRpRC`.
- Register structure: Models a 1024-bit `DMR` as `{WACC, WACC_HI}`, each WACC as pairs of DMR-row pairs, and `DMRp` as consecutive DMR pairs.
- Dependencies: Uses base `PPCReg` and `PPCRegisterClassWithSize` from earlier TableGen files; operand declarations reuse `PPCRegOperand` and the ACC asm operand class for `wacc`/`wacc_hi`.
- Integration role: Supplies the generated register topology that `PPCRegisterInfo.cpp`’s DMR spill/restore lowering depends on, especially subregs like `sub_wacc_lo`, `sub_dmr1`.
- Risks/study notes: The endianness- and offset-sensitive DMR spill code in C++ assumes this exact decomposition of DMR into two WACCs and eight 128-bit rows.
