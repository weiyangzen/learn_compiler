# Research: sources/llvm-project/llvm/tools/llvm-microsoft-demangle-fuzzer/DummyDemanglerFuzzer.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-microsoft-demangle-fuzzer/DummyDemanglerFuzzer.cpp`
- Purpose: standalone executable entrypoint for the Microsoft demangler fuzzer.
- Important symbols: declares `extern "C" int LLVMFuzzerTestOneInput(...)` and forwards argv-driven corpus execution to `llvm::runFuzzerOnInputs`.
- Dependencies: only `llvm/FuzzMutate/FuzzerCLI.h` plus the fuzz target symbol from the companion `.cpp`.
- Integration role: enables non-libFuzzer build/test execution for CI or local sanity checks.
- Risks: none in logic; it is a thin adapter.
- Study notes: useful when studying LLVM fuzzers because it shows how corpus replay is wired without sanitizer/fuzzer runtime.
