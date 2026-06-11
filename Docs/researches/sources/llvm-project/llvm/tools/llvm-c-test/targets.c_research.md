# Research: sources/llvm-project/llvm/tools/llvm-c-test/targets.c

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-c-test/targets.c`
Purpose: prints available LLVM targets via the C API. Important symbols: `llvm_targets_list`, `LLVMInitializeAllTargetInfos`, `LLVMInitializeAllTargets`, and iteration over `LLVMGetFirstTarget`/`LLVMGetNextTarget`. Dependencies: `llvm-c/TargetMachine.h`. Integration role: tiny discovery/smoke test for target registration and metadata exposure. Study note: it reports JIT capability inline, which is the only extra classification.
