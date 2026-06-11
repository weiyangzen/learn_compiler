# Research: sources/llvm-project/llvm/tools/llvm-profgen/Options.h

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/Options.h`
Purpose: declares cross-file command-line option globals for `llvm-profgen`.

Important symbols/configuration:
- Externs: `ProfGenCategory`, `OutputFilename`, `ShowDisassemblyOnly`, `ShowSourceLocations`, `SkipSymbolization`, `ShowDetailedWarning`, `InferMissingFrames`, `EnableCSPreInliner`, `UseContextCostForPreInliner`, `LoadFunctionFromSymbol`, `TimeProfGen`.

Dependencies:
- LLVM `CommandLine`.

Integration role:
- Shared declaration point so multiple source files can reference the same `cl::opt` instances defined elsewhere.

Risks:
- Global option state is pervasive and hidden; behavior can change from distant definitions.

Study notes:
- This header is the index of top-level profgen toggles that affect parsing, symbolization, inference, and timing.
