# Research: sources/llvm-project/llvm/tools/llvm-opt-fuzzer/llvm-opt-fuzzer.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-opt-fuzzer/llvm-opt-fuzzer.cpp`
- Main fuzz target for LLVM optimization pipelines. It parses mutated bitcode, normalizes target/data layout, runs a configured pass pipeline, and aborts on invalid post-pass IR.
- Important symbols: CLI opts `TargetTripleStr` and `PassPipeline`; globals `Mutator` and `TM`; `createOptMutator`; exported fuzzer hooks `LLVMFuzzerCustomMutator`, `LLVMFuzzerTestOneInput`, `LLVMFuzzerInitialize`; fatal handler `handleLLVMFatalError`.
- Dependencies: `IRMutator` strategies (`InjectorIRStrategy`, `InstDeleterIRStrategy`, `InstModificationIRStrategy`), `parseAndVerify`/`parseFuzzerCLOpts` from FuzzerCLI, target initialization, `PassBuilder`, and target-machine creation via `codegen::createTargetMachineForTriple`.
- Integration role: combines corpus mutation with pass-manager execution. The custom mutator aggressively filters out malformed or unverifiable outputs by reserializing and reparsing bitcode before returning it to the fuzzer.
- Risks / study notes: initialization requires both `-mtriple` and `-passes`; missing either exits immediately. The custom mutator returns `0` for invalid mutations, which protects corpus quality but may reduce exploration if verifier/parser gaps are large.
