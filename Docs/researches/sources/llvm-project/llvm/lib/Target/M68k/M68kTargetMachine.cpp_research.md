# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kTargetMachine.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kTargetMachine.cpp`
Registers the target, initializes passes, owns subtarget caching, and defines the codegen pipeline. Important parts are `LLVMInitializeM68kTarget`, effective reloc/code-model helpers, per-function subtarget selection from function attributes, `createMachineFunctionInfo`, and `M68kPassConfig` which inserts ISel, global-base setup, pseudo expansion, and MOVEM collapsing. Dependencies include both SelectionDAG and GlobalISel pipelines; notable risk is dual-path maintenance and explicit `llvm_unreachable` for kernel code model.
