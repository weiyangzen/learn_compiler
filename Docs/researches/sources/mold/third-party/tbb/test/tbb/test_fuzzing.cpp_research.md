# Research: sources/mold/third-party/tbb/test/tbb/test_fuzzing.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_fuzzing.cpp`
- Purpose: libFuzzer entrypoint for environment-variable handling paths.
- Important symbols/configuration: `LLVMFuzzerTestOneInput`; randomizes a fixed set of env vars including `INTEL_ITTNOTIFY_GROUPS`, `KMP_FOR_TCHECK`, `TBB_ENABLE_SANITIZERS`, `TBB_VERSION`; invokes `std::system(CMD)` and traps on nonzero exit.
- Dependencies: LLVM’s `FuzzedDataProvider`; platform split between `_putenv_s` and `setenv`; external `CMD` macro must be supplied by the fuzzing build.
- Integration role: lightweight fuzz harness for process-start/config parsing behavior rather than pure library APIs.
- Risks: execution depends on external command wiring and process environment; failures are coarse (`__builtin_trap()`), and side effects are process-global, so isolation matters.
- Study notes: coverage value is in the env-var corpus, not in data-shape complexity; this is a harness stub, not a self-contained behavioral test.
