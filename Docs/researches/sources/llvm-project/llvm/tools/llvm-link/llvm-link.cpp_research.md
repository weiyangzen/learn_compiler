# Research: sources/llvm-project/llvm/tools/llvm-link/llvm-link.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-link/llvm-link.cpp`
- Purpose: CLI linker for LLVM IR/bitcode, with archive handling, override semantics, optional internalization, and ThinLTO-style function import testing.
- Important symbols/config: positional `InputFilenames`, `OverridingInputs`, `Imports`, `SummaryIndex`, `Internalize`, `OnlyNeeded`, `DisableLazyLoad`, `IgnoreNonBitcode`; `LLVMLinkDiagnosticHandler`; `ModuleLazyLoaderCache`; `linkFiles`; `importFunctions`.
- Dependencies: `parseIR`/`getLazyIRModule`, `Linker`, `Archive`, verifier, summary index loading, `FunctionImporter`, `renameModuleForThinLTO`, `internalizeModule`.
- Integration role: links regular inputs first, then `-override` inputs with `OverrideFromSrc`; can import selected functions using a supplied summary index to simulate ThinLTO backend behavior; writes LLVM assembly or bitcode.
- Risks: archive loading hard-fails on non-bitcode members unless hidden `-ignore-non-bitcode`; summary index is reloaded repeatedly inside loops; verification is intentionally skipped in some ODR-debug-info cases; first module is special because some flags/internalization do not apply to it.
- Study notes: `linkFiles` is the main execution path; `ApplicableFlags` evolution explains first-vs-later module semantics; `importFunctions` synthesizes an import map from CLI strings instead of index-driven planning.
