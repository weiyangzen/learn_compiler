# Research: sources/llvm-project/llvm/tools/llvm-microsoft-demangle-fuzzer/CMakeLists.txt

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-microsoft-demangle-fuzzer/CMakeLists.txt`
- Purpose: build script for a libFuzzer target plus a dummy-main fallback target.
- Important symbols/config: `LLVM_LINK_COMPONENTS` includes `Demangle`, `FuzzerCLI`, and `Support`; `add_llvm_fuzzer()` builds `llvm-microsoft-demangle-fuzzer` from the real fuzz target plus `DUMMY_MAIN DummyDemanglerFuzzer.cpp`.
- Dependencies: relies on LLVM’s fuzzer CMake helpers and the demangler library.
- Integration role: makes the fuzzer buildable both with libFuzzer and in standalone test mode.
- Risks: link components are minimal; any new demangler dependencies must be reflected here or link failures will surface.
- Study notes: the `DUMMY_MAIN` pattern is standard LLVM fuzzing infrastructure for running corpus inputs without libFuzzer.
