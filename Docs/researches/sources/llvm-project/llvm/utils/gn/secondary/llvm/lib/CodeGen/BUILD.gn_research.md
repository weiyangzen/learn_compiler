# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/BUILD.gn`
Purpose: defines `LLVMCodeGen`, the main target-independent machine-code generation library. Key symbols/config: `public_deps` expose `llvm-config`; deps pull in IR, bitcode IO, CGData, codegen types, MC, profile data, targets, and transforms; source list spans register allocation, schedulers, MIR infrastructure, lowering, EH/GC, stack protection, machine analyses, and many passes. Integration: virtually every backend codegen target depends here. Risks/study: extremely large surface with many subdomains; start from `CodeGen.cpp`, `TargetPassConfig.cpp`, MIR core types, and register allocation pipeline before target-specific code.
