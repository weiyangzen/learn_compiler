# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/lc-linker-optimization-hint.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/lc-linker-optimization-hint.s`
- Purpose: Test that `llvm-objcopy` preserves `LC_LINKER_OPTIMIZATION_HINT` in ARM64 Mach-O objects. It emits an `adrp`/`add` pair and annotates them with `.loh AdrpAdd`.
- Dependencies/integration/risk/study notes: Uses `llvm-objdump --macho --link-opt-hints` before and after objcopy and diffs the output. The core integration detail is that `.loh` metadata is extra load-command content, not ordinary text relocation data.
