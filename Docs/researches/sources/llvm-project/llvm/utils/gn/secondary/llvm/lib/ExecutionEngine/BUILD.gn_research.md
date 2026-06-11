# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/ExecutionEngine/BUILD.gn`
Purpose: defines `LLVMExecutionEngine`, the base JIT/execution support library. Key symbols/config: public `llvm-config`; sources include engine core, C bindings, GDB registration listener, section memory manager, and `TargetSelect.cpp`. Dependencies: Orc target-process pieces, IR, MC, Object, Target, TargetParser. Integration: common base for Interpreter, MCJIT, and Orc. Risks/study: target selection and registration side effects matter for embedders.
