# Research: sources/llvm-project/llvm/tools/opt/optdriver.cpp

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt/optdriver.cpp`
Purpose: main `opt` driver implementation, handling CLI parsing, IR loading, target setup, remarks, legacy/new PM selection, and output writing.  
Important symbols/deps: extensive `cl::opt` configuration, `shouldPinPassToLegacyPM`, `shouldForceLegacyPM`, `optMain`, `TimeTracerRAII`; depends on IR parsing, target creation, pass registries, plugins, debugify, remarks streaming, and both pass managers.  
Integration/risk/study notes: this is the orchestration layer for all of `opt`; the main architectural seam is the `UseNPM` decision and handoff into `runPassPipeline`, while the legacy path still contains large amounts of pass setup, verifier insertion, output buffering, and “run twice” determinism checking.
