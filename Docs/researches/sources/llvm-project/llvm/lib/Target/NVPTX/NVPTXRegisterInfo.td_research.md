# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXRegisterInfo.td

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXRegisterInfo.td`
Purpose: TableGen source for NVPTX registers and register classes.

Key symbols/configuration: special stack registers `VRFrame32/64`, `VRFrameLocal32/64`, `VRDepot`; small physical placeholder registers `P*`, `RS*`, `R*`, `RL*`, `RQ*`; `ENVREG0..31`; register classes `B1/B16/B32/B64/B128/SpecialRegs`.

Dependencies/integration: generates `NVPTXGenRegisterInfo.inc`, must stay consistent with `NVPTXUtilities::packed_types()` and runtime register-class naming helpers.

Risks: comments explicitly warn that adding vector types requires updating `packed_types()`. Register-class membership drives legalization and codegen assumptions.

Study notes: despite PTX’s virtual-register model, a minimal physical-register set is defined to satisfy LLVM’s SDAG/MachineInstr infrastructure.
