# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcMachineFunctionInfo.h

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcMachineFunctionInfo.h`
Purpose: declares SPARC-specific per-`MachineFunction` state used during lowering and frame/call handling.

Important symbols/configuration: fields are `GlobalBaseReg`, `VarArgsFrameOffset`, `SRetReturnReg`, and `IsLeafProc`. Constructors zero-initialize all fields. Accessors expose setters/getters, and `clone` is overridden.

Dependencies/integration: derives from `MachineFunctionInfo`; created by `SparcTargetMachine`. `GlobalBaseReg` likely supports PIC/global base logic, `VarArgsFrameOffset` supports varargs lowering, `SRetReturnReg` supports struct return ABI, and `IsLeafProc` feeds frame/call decisions.

Risks: this class carries ABI-relevant state but does not enforce invariants. Callers must set the fields consistently; otherwise frame layout or return handling can silently diverge.

Study notes: use this as a checklist of SPARC backend per-function state. It is intentionally small, suggesting most target state lives in `SparcSubtarget`, frame lowering, or instruction lowering.
