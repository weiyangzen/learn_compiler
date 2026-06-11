# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXTHead.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXTHead.td`
- Purpose: large T-Head extension file covering scalar bit/shift ops, conditional moves, MACs, pair loads/stores, indexed/update memory ops, cache/sync ops, and vector dot-product instructions.
- Important symbols/config: custom SDNodes (`th_lwud`, `th_lwd`, `th_ldd`, `th_swd`, `th_sdd`), operand helpers (`immthree`, `immfour`, `tuimm2`, `uimm2_3`, `uimm2_4`), instruction templates (`THShiftALU_rri`, `THLoadPair`, `THLoadIndexed`, `THLoadUpdate`, `THCacheInst_*`, `THInstVdot*`), and pseudo families `PseudoTH_VMAQA*`.
- Dependencies: feature-predicate matrix is broad (`HasVendorXTHeadBa/Bb/Bs/CondMov/Mac/MemPair/MemIdx/FMemIdx/Vdot/Cmo/Sync`, `IsRV64`, `HasStdExtF/D`); patterns rely on generic helpers like `AddrRegRegScale3`, `VPatTernaryWithPolicy`, `VPseudoTernaryW_*`.
- Integration role: mixes concrete ISA encodings with aggressive pattern lowering from generic IR operations, custom SDNodes, intrinsics, and special addressing modes; vector-dot codegen uses widened pseudo families over a custom LMUL list.
- Risks/study notes: there is a lot of hand-packed encoding and address-pattern logic, so subtle mismatches are possible; several schedule assignments deserve verification because some `LUR*`/`SUR*` forms visibly reuse `WriteLDB`; pre/post-update memory ops encode semantics through distinct opcodes rather than a shared mode bit.
