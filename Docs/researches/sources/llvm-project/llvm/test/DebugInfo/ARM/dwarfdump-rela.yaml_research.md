# Research: sources/llvm-project/llvm/test/DebugInfo/ARM/dwarfdump-rela.yaml

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/ARM/dwarfdump-rela.yaml`
YAML2OBJ test for ARM RELA relocation handling in debug info, including an intentionally artificial `R_ARM_REL32` reference from a CU to a base-type DIE. It validates that `llvm-dwarfdump` resolves both string and type references correctly; risk is relocation-form arithmetic mistakes.
