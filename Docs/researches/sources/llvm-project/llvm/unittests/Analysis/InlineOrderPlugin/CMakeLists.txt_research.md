# Research: sources/llvm-project/llvm/unittests/Analysis/InlineOrderPlugin/CMakeLists.txt

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/InlineOrderPlugin/CMakeLists.txt`
Purpose: builds a test-only inline order plugin module, parallel to the advisor plugin.

Important symbols/configuration:
- Same platform guard and `LLVM_BUILD_LLVM_DYLIB` exception as the advisor plugin.
- `unset(LLVM_LINK_COMPONENTS)` keeps the plugin dependent on host-process symbols.
- `add_llvm_library(InlineOrderPlugin MODULE BUILDTREE_ONLY ...)`.
- Output is placed next to the test executable.
- Depends on `intrinsics_gen` and is wired into `AnalysisTests`.

Dependencies:
- LLVM CMake plugin macros and the dynamic pass plugin loader model.

Integration role:
- Provides the plugin artifact used to test dynamic `InlineOrder` registration and loading behavior.

Risks:
- Same portability caveat as the advisor plugin: skipped on Windows-like configurations without the shared LLVM dylib.
- Folder property differs from the advisor plugin (`"Tests"` vs `"LLVM/Tests"`), which is cosmetic but mildly inconsistent.

Study notes:
- This file mainly documents build-time expectations for dynamically loaded analysis-order customization.
