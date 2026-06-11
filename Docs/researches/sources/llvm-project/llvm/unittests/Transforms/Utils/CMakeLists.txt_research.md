# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/CMakeLists.txt

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CMakeLists.txt`

- Purpose: defines the `UtilsTests` unittest target and its LLVM link dependencies.
- Important configuration:
  - `LLVM_LINK_COMPONENTS` includes `Analysis`, `AsmParser`, `BitWriter`, `Core`, `ProfileData`, `Support`, `TransformUtils`, `Passes`, `Vectorize`.
  - `add_llvm_unittest(UtilsTests ...)` enumerates the transform utility test sources compiled into the suite.
- Dependencies/integration role: this is the build-time manifest tying the visible `Transforms/Utils` unit tests to the LLVM component graph; inclusion of `AsmParser` explains the frequent `parseAssemblyString` usage in tests, and `ProfileData` supports tests touching profiling metadata.
- Risks:
  - missing a source file here silently excludes its coverage from the test binary;
  - link-component drift can mask undeclared dependencies until build or platform variation exposes them.
- Study notes: use this file as the authoritative scope for the `UtilsTests` target, but not as proof of per-test runtime dependency beyond link-time availability.
