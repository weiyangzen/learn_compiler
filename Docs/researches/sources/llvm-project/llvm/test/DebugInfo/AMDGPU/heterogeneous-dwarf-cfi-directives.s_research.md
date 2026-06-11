# Research: sources/llvm-project/llvm/test/DebugInfo/AMDGPU/heterogeneous-dwarf-cfi-directives.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/AMDGPU/heterogeneous-dwarf-cfi-directives.s`
Assembler test for AMDGPU-specific heterogeneous CFI directives that describe register pairs, vector lanes, offsets, and masks. Key directives are `.cfi_llvm_register_pair`, `.cfi_llvm_vector_registers`, `.cfi_llvm_vector_offset`, and `.cfi_llvm_vector_register_mask`; the FileCheck focus is on emitted `DW_CFA_expression` forms and absence of unrelated expressions.
