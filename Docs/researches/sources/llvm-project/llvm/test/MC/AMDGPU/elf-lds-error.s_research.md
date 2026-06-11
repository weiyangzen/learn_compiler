# Research: sources/llvm-project/llvm/test/MC/AMDGPU/elf-lds-error.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/elf-lds-error.s`
Purpose: negative test for `.amdgpu_lds` directive validation. Important checks cover oversized size, oversized alignment, negative size, non-power-of-two/zero alignment, and malformed directive spelling without whitespace. Dependencies are assembler directive parsing and symbol/LDS metadata validation. Integration role: prevents invalid LDS declarations from reaching object emission. Risks/study notes: this is pure directive-front-end coverage; it complements the positive relocation/symbol test in `elf-lds.s`.
