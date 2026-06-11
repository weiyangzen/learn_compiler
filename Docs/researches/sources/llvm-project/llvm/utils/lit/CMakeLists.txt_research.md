# Research: sources/llvm-project/llvm/utils/lit/CMakeLists.txt

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lit/CMakeLists.txt`
CMake logic for lit’s own test suite: configures `lit.site.cfg`, defines `prepare-check-lit` to copy tests into the build dir, and registers `check-lit` depending on `FileCheck`, `not`, `split-file`, and prep. Role is test-suite packaging that avoids dirtying the source tree. Risk/study: test copying is delayed to run time specifically to avoid stale copied tests.
