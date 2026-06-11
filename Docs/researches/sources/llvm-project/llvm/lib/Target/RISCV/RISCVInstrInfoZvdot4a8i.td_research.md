# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvdot4a8i.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvdot4a8i.td`
- Purpose: experimental vector 4x8-bit dot-product accumulate extension `Zvdot4a8i`.
- Important symbols/configuration: real instructions `VDOT4A_*`, `VDOT4AU_*`, `VDOT4ASU_*`, `VDOT4AUS_VX`; VL SDNodes `riscv_vdot4a_vl` etc.; pseudo families over E32 vector types with passthru/tied-destination semantics.
- Dependencies: uses RVV instruction templates (`RVInstVV/VX`, `VPseudoBinaryV_*`, ternary policy helpers) and `HasStdExtZvdot4a8i`.
- Integration role: adds vector ISA support and maps both VL DAG nodes and explicit intrinsics to pseudo instructions, handling the unusual operand order where `vd` is both accumulator and destination.
- Risks: accumulator tie constraints (`$vd = $vd_wb`) and differing VV/VX availability (`VDOT4AUS` lacks VV) are easy to mishandle in later refactors.
- Study notes: this file is mostly about preserving operand-order semantics across real instructions, pseudos, and intrinsic patterns.
