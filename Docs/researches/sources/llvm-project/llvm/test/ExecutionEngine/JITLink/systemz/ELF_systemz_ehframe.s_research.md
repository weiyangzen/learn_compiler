# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_ehframe.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_ehframe.s`
Purpose: debug-log test for `.eh_frame` record splitting and edge fixing on SystemZ. `main` has CFI directives and exception calls so the emitted `.eh_frame` contains a CIE and FDE; `FileCheck` matches `DWARFRecordSectionSplitter` and `EHFrameEdgeFixer` traces. Dependencies are phony externals and assert-enabled debug logging. Integration role: validates internal JITLink EH-frame graph construction rather than runtime behavior; risk is log-format coupling.
