# Research: sources/llvm-project/llvm/unittests/CodeGen/CMakeLists.txt

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/CMakeLists.txt`
- Purpose: defines the main `CodeGenTests` target and includes subdirectories for `GlobalISel` and `CGPluginTest`.
- Important symbols/configuration: large `LLVM_LINK_COMPONENTS` set spanning analysis, asm, codegen, MC, passes, targets, etc.; long source list for core codegen unit tests.
- Dependencies: `LLVMTestingSupport` privately linked.
- Integration role: central build manifest for LLVM codegen unit coverage.
- Risks: this target has a very broad dependency surface; link or configuration churn in many subsystems can affect it.
- Study notes: plugin tests are separated into a subdirectory rather than folded into the main source list because they require extra build artifacts and dynamic-loading setup.
