# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZimop.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZimop.td`
- Purpose: defines standard may-be-operations (`Zimop`) as parameterized opcode families and corresponding target DAG nodes.
- Important symbols/configuration: custom bit-sliced templates `RVInstIMopr` / `RVInstRMoprr`; SDNodes `riscv_mop_r` / `riscv_mop_rr`; generated instructions `MOP_R_0..31` and `MOP_RR_0..7`; direct patterns mapping integer immediates to exact op variants.
- Dependencies: uses `OPC_SYSTEM`, general GPR classes, and `HasStdExtZimop`.
- Integration role: provides a generic backend representation for architecturally reserved/implementation-defined operations, which other features like `Zicfiss` reuse through pseudos.
- Risks: unusual bit placement across imm fields is easy to misread. Generated instruction numbering must stay aligned with pattern indices.
- Study notes: the main abstraction is “indexed opcode family,” not custom semantics.
