# Research: sources/llvm-project/llvm/tools/llc/NewPMDriver.cpp

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/llc/NewPMDriver.cpp`
- Purpose: new-pass-manager backend driver for `llc`, including MIR parsing, pass pipeline construction, codegen execution, diagnostics, and optional pipeline printing.
- Important symbols: `LLCDiagnosticHandler::handleDiagnostics`, `compileModuleWithNewPM`, hidden opts `regalloc-npm` and `debug-pass-manager`.
- Dependencies: new PM analysis/manager types, target codegen pipeline builders, MIR parser/printer, verifier, standard instrumentations, target library/runtime analyses.
- Integration role: alternate `llc` execution path that constructs and runs the codegen pipeline under the new PM.
- Risks: custom `--passes` only works for `.mir` input and only after instruction selection; non-seekable binary outputs need buffering; diagnostics are treated as fatal through `Context.getDiagHandlerPtr()->HasErrors`.
- Study notes: the function builds all analysis managers, cross-registers proxies, registers target/runtime/libcall analyses, then either parses a custom MIR machine-pass pipeline or asks `TargetMachine::buildCodeGenPipeline` for the default one.
