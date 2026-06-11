# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.td

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.td`
- Purpose/integration: TableGen source of truth for RISC-V registers, subregister indices, register classes, vector tuple classes, special registers, and related allocation metadata.
- Key symbols/config: register builders (`RISCVReg*`, `RISCVCapReg`), subreg indices (`sub_16`, `sub_32`, `sub_vrm*`, `sub_gpr_even/odd`), GPR/FPR/YGPR/vector/tile/mask classes, cost hints (`CostPerUse`), dwarf mappings, pair registers (`GPRPair`), RVV classes (`VR`, `VRM2`, `VRN<n>M<m>`), and non-allocatable CSRs like `VL`, `VTYPE`, `FRM`, `FFLAGS`, `SSP`.
- Core logic/deps: expresses allocation order, compressibility bias, CHERI capability aliases, Zhinx-in-GPR float classes, even/odd pair structure for Zilsd, RVV LMUL/NF metadata via `TSFlags`, and large metaprogramming helpers (`NFList`, `SubRegSet`, `IndexSet`, `VRegList`, `VTupRegList`) to generate tuple register classes.
- Risks/study notes: many backend invariants depend on this file exactly matching assumptions in `RISCVRegisterInfo.cpp` and generated code. Changes here affect encoding/decoding, DWARF numbering, allocatability, register pressure, and operand class legality simultaneously; RVV tuple generation is especially subtle.
