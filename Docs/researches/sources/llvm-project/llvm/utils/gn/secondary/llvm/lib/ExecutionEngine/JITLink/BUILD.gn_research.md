# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/JITLink/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/JITLink/BUILD.gn`
Purpose: defines `LLVMJITLink`, the modern object linking library for JIT use cases. Key symbols: TableGen `COFFOptions`; sources cover COFF/ELF/MachO/XCOFF graph builders, per-arch linkers, EH/unwind handling, memory management, and generic link graph logic. Dependencies: BinaryFormat, Orc shared/target-process, Object, Option, Support, TargetParser. Integration: core backend for Orc JIT linking and `llvm-jitlink`. Risks/study: architecture/object-format matrix is broad; start with `JITLink.cpp`, graph builders, and per-format entry points.
