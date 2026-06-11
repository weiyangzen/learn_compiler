# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/RuntimeDyld/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/RuntimeDyld/BUILD.gn`
Purpose: defines `LLVMRuntimeDyld`, the older runtime object loader/linker. Key symbols: symbol abstraction, memory manager, generic runtime dyld plus COFF/ELF/MachO backends and MIPS target support. Dependencies: config, `MC`, `Object`, `Support`, `TargetParser`. Integration: backing layer for MCJIT and some Orc compatibility pieces. Risks/study: legacy but still widely referenced; keep it distinct from JITLink.
