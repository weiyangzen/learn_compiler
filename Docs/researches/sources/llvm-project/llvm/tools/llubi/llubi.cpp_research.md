# Research: sources/llvm-project/llvm/tools/llubi/llubi.cpp

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llubi/llubi.cpp`
Purpose: CLI frontend for the UB-aware interpreter in `lib/Context.h`, loading LLVM IR/bitcode, synthesizing `argv`, configuring execution limits, and returning process-style exit codes. Important symbols: many `cl::opt`s for execution policy (`MaxMem`, `MaxSteps`, `VScale`, `Deterministic`, `UndefBehavior`, `NaNPropagationBehavior`), `VerboseEventHandler`, and the `main` flow that builds `ubi::Context`, allocates `argv` objects, and calls `Ctx.runFunction`. Dependencies: LLVM IR parsing/types/TLI plus the custom `ubi` runtime types (`Context`, `AnyValue`, `ProgramExitInfo`, `Pointer`). Integration role: this is the user-facing shell around the interpreter, translating LLVM modules and host CLI state into the interpreter’s memory model and event callbacks. Risks/study notes: entry-signature handling is intentionally permissive and may pass nulls for mismatched `main`; return-code truncation to 8 bits is explicit; memory allocation for `argv` is interpreter-global, so failures here reflect runtime limits rather than parse failure.
