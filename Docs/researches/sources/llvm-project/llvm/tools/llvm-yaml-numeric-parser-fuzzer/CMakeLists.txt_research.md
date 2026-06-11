# Research: sources/llvm-project/llvm/tools/llvm-yaml-numeric-parser-fuzzer/CMakeLists.txt

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-yaml-numeric-parser-fuzzer/CMakeLists.txt`
Purpose: build configuration for the YAML numeric-parser fuzzer target.

Important symbols/configuration:
- Links `Support` and `FuzzerCLI`.
- `add_llvm_fuzzer` builds `llvm-yaml-numeric-parser-fuzzer` from the real fuzz target plus `DUMMY_MAIN`.

Dependencies/integration:
- The dummy main enables running regression-style input corpora without linking libFuzzer directly.

Risks:
- Build behavior depends on LLVM’s `add_llvm_fuzzer` macro and the surrounding fuzzing toolchain setup.

Study notes:
- Minimal CMake file; the notable part is the explicit dummy-main wiring.
