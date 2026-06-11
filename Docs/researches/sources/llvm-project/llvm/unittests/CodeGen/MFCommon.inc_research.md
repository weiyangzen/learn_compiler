# Research: sources/llvm-project/llvm/unittests/CodeGen/MFCommon.inc

Source group: `group-007234-87311f7aa05b`
Grouped report: `Docs/researches/groups/group-007234-87311f7aa05b_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/MFCommon.inc`
- Purpose: shared test-only scaffolding for CodeGen unit tests that need `MachineFunction`/`MachineInstr` construction without depending on a real backend.
- Important symbols: `BogusTargetLowering`, `BogusFrameLowering`, `BogusRegisterInfo`, `BogusTargetInstrInfo`, `BogusSubtarget`, `BogusTargetMachine`, plus helpers `createTargetMachine()` and `createMachineFunction(...)`.
- Configuration/dependencies: stubs out required target interfaces with minimal implementations; `BogusTargetMachine` manually seeds `MCAsmInfo`, `MCRegisterInfo`, and `MCSubtargetInfo` because the triple is empty.
- Integration role: enables tests like `LexicalScopesTest` and `MachineBasicBlockTest` to allocate MIR objects and use `BuildMI` without target-specific setup cost.
- Risks: behavior is intentionally skeletal. Any test that accidentally relies on real register classes, frame lowering, or target lowering semantics will get misleading results.
- Study notes: `TargetOptions::EmitCallSiteInfo = true` is explicitly enabled; `MachineModuleInfo` in `createMachineFunction` is temporary, so this helper is suitable for isolated `MachineFunction` construction, not broader module/MMI interaction tests.
