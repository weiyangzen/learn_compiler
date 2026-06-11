# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/RuntimeLibs/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/RuntimeLibs/BUILD.gn`
Builds `LLVMBOLTRuntimeLibs` for bundled runtime support such as instrumentation and hugify helpers. It depends on generated `RuntimeLibraryVariables`, `Core`, `Passes`, JITLink, and object support, and exposes `target_gen_dir` includes. The hardcoded `CMAKE_INSTALL_FULL_LIBDIR=""` is a compatibility hack and an obvious maintenance risk.
