# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAsmPrinter.h

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAsmPrinter.h`
- Purpose: declaration of the NVPTX-specific `AsmPrinter` subclass and its helper `AggBuffer`.
- Important symbols/configuration: `NVPTXAsmPrinter`, `AggBuffer`, `VRegMapping`, `localDecls`, `EmitGeneric`, overrides for `emitStartOfAsmFile`, `emitFunctionEntryLabel`, `emitInlineAsm`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `createDwarfDebug`, `runOnMachineFunction`.
- Dependencies: includes NVPTX target headers, LLVM codegen/IR/MC interfaces, and exposes linkage with `NVPTXTargetStreamer` plus `DwarfDebug`.
- Integration role: defines the printer API used by pass registration and the rest of the backend; `EmitGeneric` captures CUDA-vs-OpenCL style generic-pointer emission policy at construction time.
- Risks: state is partly module-global (`GlobalsEmitted`, `localDecls`) and partly per-function (`MRI`, `VRegMapping`), so lifecycle assumptions matter. `emitGlobalVariable` is intentionally a no-op because NVPTX emits globals earlier than generic `AsmPrinter`.
- Study notes: `AggBuffer` documents the backend’s aggregate-initializer strategy well; header comments also explain why NVPTX bypasses normal `MCAsmStreamer` style output.
