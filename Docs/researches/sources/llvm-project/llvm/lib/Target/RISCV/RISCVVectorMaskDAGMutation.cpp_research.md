# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVVectorMaskDAGMutation.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVectorMaskDAGMutation.cpp`
- Purpose: machine-scheduler DAG mutation that adds artificial edges between RVV mask producers and `v0` users to shorten overlapping live ranges for mask values.
- Key symbols: `isCopyToV0`, `isSoleUseCopyToV0`, `RISCVVectorMaskDAGMutation::apply`, `createRISCVVectorMaskDAGMutation`; it tracks pending mask defs in `DefMask` and the latest `v0` user in `NearestUseV0SU`.
- Dependencies/integration: uses `ScheduleDAGInstrs`, `SUnit`, `SDep`, `MachineInstr`, `TargetRegisterInfo`, and RISC-V TSFlags/LMUL helpers; this is a backend-specific workaround for pressure tracking limits around physical `V0`.
- Risks/study notes: logic depends on COPY patterns into physical `V0` and only approximates pressure; LMUL=8 is explicitly exempted in one path, with a FIXME noting a better `RegPressureTracker`-based solution.
