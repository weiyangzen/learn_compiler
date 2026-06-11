# Research: sources/llvm-project/llvm/tools/llc/NewPMDriver.h

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/llc/NewPMDriver.h`
- Purpose: declarations for the new-PM llc driver entry point and diagnostic handler.
- Important symbols: `VerifierKind`, `LLCDiagnosticHandler`, `compileModuleWithNewPM`.
- Dependencies: LLVM diagnostic handler base class, `CodeGenFileType`, forward declarations for module/target/output types.
- Integration role: keeps the new PM interface separate from `llc.cpp` to reduce header coupling between old/new PM code.
- Risks: interface is broad and parameter-heavy, so call sites must prepare already-parsed IR/MIR, target machine, outputs, TLI, verifier mode, and requested pipeline accurately.
- Study notes: `VerifierKind` makes verification policy explicit at the driver boundary: none, input/output, or each pass.
