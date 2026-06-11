# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCTargetDesc.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCTargetDesc.cpp`
Registers the XCore MC layer and defines the target streamer implementation for `.cc_top` / `.cc_bottom` directives. It is the main MC bootstrap file for the backend.

Key pieces: generated `InitXCoreMCInstrInfo`, `InitXCoreMCRegisterInfo`, and `createXCoreMCSubtargetInfoImpl`; `createXCoreMCAsmInfo` also seeds initial CFA state as `SP`; `createXCoreMCInstPrinter` returns `XCoreInstPrinter`. `XCoreTargetAsmStreamer` emits target-specific section markers for data/functions, and `LLVMInitializeXCoreTargetMC` registers all factories with `TargetRegistry`.

Dependencies include target-info access (`getTheXCoreTarget()`), generated instruction/register/subtarget metadata, `MCCFIInstruction`, and `XCoreTargetStreamer`. Integration role: this is the join point between generated target metadata and LLVM’s MC registry.

Risks/study notes: the custom `.cc_top/.cc_bottom` directives are ABI/toolchain-significant XCore syntax; if consumers do not understand them, emitted assembly may be unusable.
