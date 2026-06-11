# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXSfmm.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXSfmm.td`
- Purpose: defines SiFive matrix/tile extensions (`Xsfmm*`) including tile state setup, tile loads/stores, tile-register moves, matmul instructions, and associated pseudos.
- Important symbols/config: `XSfmmVTypeOp` parses/prints custom vtype immediates; `twiden` is a dedicated pseudo operand; core instruction templates are `SFInstSetSingle`, `SFInstTileMemOp`, `SFInstTileMoveOp`, `SFInstMatmulF/F8/I8`, `SFInstSetZero`, and `SFInstVtDiscard`.
- Dependencies: uses tile register classes (`TR`, `TRM2`, `TRM4`), RVV state (`VL`, `VTYPE`, `FRM`), feature predicates like `HasVendorXSfmmbase`, `HasVendorXSfmm32a8i`, `HasVendorXSfmm32a8f`, and intrinsic names `int_riscv_sf_*`.
- Integration role: real instructions expose the encoding surface, while pseudos carry extra semantic operands (`atm`, `atn`, `atk`, `sew`, `twiden`, rounding mode) needed during codegen; `PseudoSF_VSETTNT*` expands back to `VSETVLI`.
- Risks/study notes: most tile pseudos are side-effecting because they manipulate implicit tile/vector state, not just registers; only some pattern families are present here (store/move/vtdiscard), so tile-load/matmul lowering is split across additional logic; FRM-sensitive matmul pseudos use `hasPostISelHook` and `BaseInstr`, which is an important customization point.
