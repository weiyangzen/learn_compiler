# Research: sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXMCTargetDesc.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXMCTargetDesc.cpp`
- Purpose: registers NVPTX MC-layer factories.
- Important symbols/config: creates MC instruction info, register info, subtarget info, instruction printer, and target streamers; `LLVMInitializeNVPTXTargetMC()` loops over 32-bit and 64-bit NVPTX targets and registers all pieces.
- Dependencies/integration: uses generated `NVPTXGenInstrInfo.inc`, `NVPTXGenSubtargetInfo.inc`, `NVPTXGenRegisterInfo.inc`; bridges `TargetInfo` singletons to MC services.
- Risks/study notes: note the hardcoded “no return-address register” init (`InitNVPTXMCRegisterInfo(X, 0)`) and syntax-variant handling in printer creation.
