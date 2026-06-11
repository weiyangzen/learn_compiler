# Research: sources/llvm-project/llvm/unittests/Analysis/ReplaceWithVecLibTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/ReplaceWithVecLibTest.cpp`
- Purpose: debug-build-only regression test for `ReplaceWithVeclib`, specifically validating graceful handling of vector-function ABI mappings whose replacement signatures do or do not match the intrinsic being replaced.
- Important symbols: `parseIR`, fixture `ReplaceWithVecLibTest`, helper `run(const VecDesc&, const char *IR)`, and `VecDesc` mappings for `"llvm.powi.f32.i32"` to SVE-style `_ZGV..._powi` names.
- Dependencies/configuration: guarded by `#ifndef NDEBUG`; builds a `TargetLibraryInfoImpl` with custom vectorizable functions, registers `TargetLibraryAnalysis`, runs a `FunctionPassManager` with `ReplaceWithVeclib`, and captures stderr with `testing::internal::CaptureStderr()` while `llvm::DebugFlag` is enabled.
- Integration role: exercises the ABI/tooling boundary between TLI vector-function descriptors and actual IR intrinsic declarations. The pass must reject signature-mismatched mappings without crashing.
- Risks: assertions only run in debug builds, so release configurations skip this coverage entirely. Output matching is string-based and tied to current debug logging text.
- Study notes: the contrast between `_ZGVsMxvu` and `_ZGVsMxvv` is the core lesson: VFABI prefix encodes parameter ABI shape, and a mismatched prefix yields a type-index diagnostic instead of replacement.
