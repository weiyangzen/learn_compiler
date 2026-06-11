# Research: sources/llvm-project/llvm/lib/Target/RISCV/TargetInfo/RISCVTargetInfo.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/TargetInfo/RISCVTargetInfo.cpp`
- Purpose: defines singleton `Target` objects for `riscv32`, `riscv64`, and big-endian variants, and registers them with LLVM.
- Key symbols: `getTheRISCV32Target`, `getTheRISCV64Target`, `getTheRISCV32beTarget`, `getTheRISCV64beTarget`, `LLVMInitializeRISCVTargetInfo`.
- Dependencies/integration: uses `TargetRegistry::RegisterTarget` and `Triple` enums; this is the entry point that makes the targets visible to the rest of LLVM.
- Risks/study notes: registration strings and triple mappings are ABI/user-facing; big-endian targets are registered without JIT flag customization beyond defaults shown here.
