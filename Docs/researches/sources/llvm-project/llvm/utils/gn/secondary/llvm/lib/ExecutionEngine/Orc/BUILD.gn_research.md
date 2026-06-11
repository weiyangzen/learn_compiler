# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/Orc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/Orc/BUILD.gn`
Purpose: defines `LLVMOrcJIT`, LLVM’s main modern JIT framework. Key symbols: many layers/plugins/utilities for COFF/ELF/MachO platforms, EPC, LLJIT, object/IR layers, speculation, remote execution, redirection, trampolines, and memory managers. Dependencies: ExecutionEngine base, JITLink, Orc Shared/TargetProcess, RuntimeDyld, IR, Object, Passes, Support, TargetParser, Transforms/Utils, WindowsDriver. Integration: top-level JIT composition layer used by `lli`, `llvm-jitlink`, and embedding APIs. Risks/study: many abstractions exist; begin with `Core.cpp`, `ExecutorProcessControl.cpp`, `LLJIT.cpp`, and one object-linking layer.
