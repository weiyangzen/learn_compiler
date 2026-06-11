# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BUILD.gn`
Purpose: defines both the generic `LLVMTarget` library and forwarding GN groups for concrete targets. Key symbols: `static_library("Target")` with generic target machine/object file sources; groups `NativeTarget`, `TargetsToBuild`, `AllTargetsAsmParsers`, `AllTargetsCodeGens`, `AllTargetsDescs`, `AllTargetsDisassemblers`, `AllTargetsInfos`, `AllTargetsMCAs` computed from imported target lists. Integration: central build-time indirection layer that mirrors CMake target conventions. Risks/study: same file participates twice in dependency chains with different labels; comments explicitly explain why this is not cyclic.
