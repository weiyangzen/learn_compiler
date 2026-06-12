# Research: sources/llvm-project/polly/include/polly/RegisterPasses.h

## Purpose

`RegisterPasses.h` declares Polly's pass-registration hooks for LLVM's pass builder and plugin interface.

## Important APIs and Data Structures

- `void registerPollyPasses(llvm::PassBuilder &PB)` registers Polly passes and pipeline parsing callbacks with LLVM's new pass manager.
- `llvm::PassPluginLibraryInfo getPollyPluginInfo()` exposes plugin metadata and callbacks.
- LLVM `legacy::PassManagerBase` is forward-declared, suggesting compatibility code may exist in implementation even though no legacy function is declared here.

## Control Flow

LLVM or a pass plugin calls `getPollyPluginInfo` or directly calls `registerPollyPasses`. Registration installs Polly pipeline names and extension points into a `PassBuilder`, enabling users to request Polly passes in textual pipelines or via default pipeline hooks.

## Dependencies

The header forward-declares LLVM pass-builder and plugin-info types instead of including their full definitions.

## Integration Points

This is the public registration surface tying `PollyFunctionPass`, `PollyModulePass`, graph printers, dump passes, and phase-manager-backed pipelines into LLVM tools such as `opt`.

## Risks

Registration code is sensitive to LLVM pass-builder API changes. Plugin metadata must match LLVM expectations; otherwise Polly may build but fail to load as a pass plugin. Pipeline names must remain stable for tests and users.

## Test and Build Signals

Build/link tests catch missing plugin symbols and API drift. Runtime tests should load the plugin or parse Polly pipelines in `opt` and confirm expected passes are available.
