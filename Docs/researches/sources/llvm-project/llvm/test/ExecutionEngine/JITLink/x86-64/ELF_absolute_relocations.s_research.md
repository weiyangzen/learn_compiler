# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_absolute_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_absolute_relocations.s`
Purpose: tests `R_X86_64_32S` signed absolute instruction immediates. `test_abs_32S` performs `movl external_data_low, %eax` and `movl external_data_high, %esi`; checks ensure the low 32 bits are encoded correctly for both a small positive and high-sign-bit address. Integration role: validates signed-immediate absolute relocations in instructions. Risk: only lower-32-bit view is asserted.
