# Research: sources/llvm-project/llvm/projects/CMakeLists.txt

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/projects/CMakeLists.txt`
- Purpose: discovers and registers external LLVM subprojects plus special-cased runtime/test projects.
- Key symbols/config: directory `GLOB`, `add_llvm_external_project`, exclusion list, and conditional runtime additions under `LLVM_BUILD_RUNTIME`.
- Dependencies/integration: integrates external project trees into the main LLVM CMake build graph.
- Risks/study notes: `GLOB` means CMake reconfiguration is needed when project directories change, and special-case lists must stay synchronized with repository layout/policy.
