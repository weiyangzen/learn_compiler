# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXVentana.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXVentana.td`
- Purpose: defines Ventana conditional-zero/masked-move operations.
- Important symbols/config: `VTMaskedMove` is the single template, producing `VT_MASKC` and `VT_MASKCN` under `Predicates = [HasVendorXVentanaCondOps]` and `DecoderNamespace = "XVentana"`.
- Dependencies: selector patterns hook into generic RISC-V DAG nodes `riscv_czero_eqz`, `riscv_czero_nez`, and `riscv_seteq/setne`.
- Integration role: supplies a branchless lowering path for conditional zeroing and equivalent compare-produced conditions.
- Risks/study notes: the implementation surface is intentionally tiny, so the main thing to verify is selector canonicalization; no pseudos or alternate forms exist here.
