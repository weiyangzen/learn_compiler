# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCSelectionDAGInfo.h

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSelectionDAGInfo.h`
- Purpose: declares PPC-specific DAG node enum extensions and the `PPCSelectionDAGInfo` hook surface.
- Important symbols/config: `PPCISD::NodeType` starts at `GENERATED_OPCODE_END` and adds custom nodes like `GlobalBaseReg`, `SRA_ADDZE`, `MFOCRF`, `READ_TIME_BASE`, `BDNZ/BDZ`, `PPC32_PICGOT`, `VADD_SPLAT`; class overrides verification and several libc-lowering entry points.
- Dependencies/integration: includes generated SDNode enum support and extends `SelectionDAGGenTargetInfo`; these node IDs are consumed by PPC isel/lowering code elsewhere.
- Risks/study notes: comments document semantic contracts for each node; enum order is ABI-internal but must stay stable relative to generated opcode space within the backend.
