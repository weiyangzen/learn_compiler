# Research: sources/llvm-project/llvm/tools/llvm-yaml-parser-fuzzer/CMakeLists.txt

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-yaml-parser-fuzzer/CMakeLists.txt`
Purpose: build configuration for the general YAML parser fuzzer.

Important symbols/configuration:
- Links `Support` and `FuzzerCLI`.
- Builds `llvm-yaml-parser-fuzzer` from the fuzz target plus `DummyYAMLParserFuzzer.cpp`.

Dependencies/integration:
- Same LLVM fuzzing infrastructure pattern as the numeric-parser fuzzer.

Risks:
- No special configuration beyond standard fuzzer wiring.

Study notes:
- Mirrors the numeric-parser fuzzer setup almost exactly.
