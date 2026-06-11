# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameLowering.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameLowering.cpp`
Implements stack-frame setup/teardown, CFA generation, callee-save handling, EH spill support, and call-frame pseudo elimination for XCore.

Important mechanics:
- Stack grows down in 4-byte words; large adjustments are chunked via `EXTSP_*`/`LDAWSP_*`.
- `emitPrologue` optionally uses `ENTSP` to fuse LR save with stack allocation, spills LR/FP manually, sets FP to `R10`, and emits DWARF CFI when needed.
- `emitEpilogue` mirrors restoration, handles `EH_RETURN` specially by restoring unwinder-provided exception state and branching to handler.
- `determineCalleeSaves` forces LR spill for efficiency or EH needs and creates special spill slots through `XCoreFunctionInfo`.
- `processFunctionBeforeFrameFinalized` reserves scavenger spill slots depending on large-frame/FP usage.

Dependencies include `XCoreInstrInfo`, `XCoreMachineFunctionInfo`, `MachineFrameInfo`, `RegisterScavenging`, target options, and DWARF CFI machinery. Integration role: this is the core ABI stack-frame implementation for the backend.

Risks/study notes: the code assumes no shrink-wrapping (`assert(&MF.front() == &MBB)`), fixed 4-byte alignment granularity, and hard size limits around immediate encodings. Large-frame handling is careful but intricate; `IfNeededExtSP`/`IfNeededLDAWSP` are worth studying first.
