# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/lli/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/lli/BUILD.gn`
Purpose: builds `lli`, the LLVM IR execution tool. Key symbols: deps on AsmParser, bitcode reader, CodeGen, ExecutionEngine/Interpreter/MCJIT/Orc stack, IRReader, Target `NativeTarget`, Instrumentation/Utils transforms; source `lli.cpp`. Integration: runtime driver selecting among interpreter/JIT paths. Risks/study: `NativeTarget` dependency means behavior is host-target oriented, unlike many multi-target tools.
