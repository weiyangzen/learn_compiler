# Research: sources/llvm-project/llvm/unittests/tools/CMakeLists.txt

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/tools/CMakeLists.txt`
- Purpose/configuration: top-level unittest build manifest for tool-related test directories.
- Integration/risk: conditionally includes `llvm-cfi-verify` only when `LLVM_TARGETS_TO_BUILD` matches `X86`, and always adds `llvm-exegesis`, `llvm-profdata`, `llvm-profgen`, and `llvm-mca`; platform/target gating here determines which tool test suites exist in a given build.
