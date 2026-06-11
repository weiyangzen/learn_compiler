# Research: sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/CMakeLists.txt

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/CGPluginTest/CMakeLists.txt`
- Purpose: builds the `CGPluginTest` unittest and its companion plugin subtree.
- Important symbols/configuration: broad `LLVM_LINK_COMPONENTS`, `EXPORT_SYMBOLS` on the unittest target, then `unset(LLVM_LINK_COMPONENTS)` before adding the plugin subdirectory.
- Dependencies: plugin support and `LLVMTestingSupport`.
- Integration role: sets up both the host test executable and the plugin artifact needed for dynamic loading tests.
- Risks: `EXPORT_SYMBOLS` is essential here; without exported test-side symbols/plugin interaction may fail at runtime.
- Study notes: this is a specialized build setup distinct from ordinary unit tests because it exercises dynamic plugin loading.
