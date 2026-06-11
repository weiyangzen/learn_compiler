# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_external_var.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_external_var.s`
Purpose: negative test for RIP-relative access to an external variable placed out of reach. `main` does `movl var(%rip), %eax`, and `-abs var=0x7fff00000000` should force relocation failure. Integration role: checks range diagnostics for COFF x86-64 PC-relative data loads. Risk: no `FileCheck`, so only nonzero failure is asserted.
