# Research: sources/llvm-project/llvm/tools/opt/NewPMDriver.cpp

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt/NewPMDriver.cpp`
Purpose: implements `runPassPipeline` and related CLI options for the new pass manager path in `opt`.  
Important symbols/deps: many `cl::opt`s for debugify, PGO, extension-point pipelines, `tryParsePipelineText`, `registerEPCallbacks`, `runPassPipeline`, `printPasses`; depends on `PassBuilder`, standard instrumentations, plugins, profile/debugify passes, and output writers.  
Integration/risk/study notes: this is the new-PM execution engine, wiring target analyses, AA pipeline parsing, plugin callbacks, verifier/debugify/profcheck instrumentation, textual pipeline parsing, and final output selection; the extension-point pipeline flags are a key customization interface, while invalid pipeline text causes explicit early failure.
