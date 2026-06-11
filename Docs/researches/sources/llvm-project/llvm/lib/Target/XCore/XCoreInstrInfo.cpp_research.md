# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrInfo.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrInfo.cpp`
Implements XCore’s `TargetInstrInfo` behavior around stack-slot recognition, branch analysis/editing, physical register copies, spill/reload emission, and immediate materialization. Important symbols are the local `CondCode` enum, branch classifiers like `IsBRU`/`IsBRT`/`IsBRF`, `analyzeBranch`/`insertBranch`/`removeBranch`, and `loadImmediate`, which prefers `MKMSK`, then `LDC_{ru6,lru6}`, then a constant-pool `LDWCP_lru6`. It depends on generated opcodes from `XCoreGenInstrInfo.inc`, `XCoreSubtarget`, `MachineFrameInfo`, and `MachineConstantPool`, and it is the main glue between generic LLVM CFG/spill logic and XCore’s concrete branch/load/store instruction forms. Risks/study notes: branch analysis only understands a narrow set of terminator patterns and bails on indirect/jump-table cases; `BytesAdded/BytesRemoved` are explicitly unsupported; large immediates are funneled through 32-bit constants because XCore registers are 32-bit.
