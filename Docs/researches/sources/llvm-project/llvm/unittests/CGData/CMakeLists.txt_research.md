# Research: sources/llvm-project/llvm/unittests/CGData/CMakeLists.txt

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CGData/CMakeLists.txt`
- Purpose: defines `CGDataTests`.
- Important symbols/configuration: links `${LLVM_TARGETS_TO_BUILD}`, `CGData`, `CodeGen`, `Core`, `Support`; sources cover outlined hash trees and stable function maps.
- Dependencies: LLVMTestingSupport is linked privately.
- Integration role: packages codegen-data serialization/data-structure tests separately from general CodeGen tests.
- Risks: inclusion of `${LLVM_TARGETS_TO_BUILD}` makes this target broad in target dependencies.
- Study notes: all four CGData sources focus on deterministic structures and record serialization.
