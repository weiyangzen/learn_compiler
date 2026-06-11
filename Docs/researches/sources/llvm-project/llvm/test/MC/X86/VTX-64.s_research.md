# Research: sources/llvm-project/llvm/test/MC/X86/VTX-64.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/VTX-64.s`
- Purpose: 64-bit VMX encoding coverage.
- Important coverage: same VMX families as the 32-bit file, adapted to `%r15` and `vmreadq`/`vmwriteq` forms plus x86-64 addressing.
- Configuration/details: validates REX prefixes on high GPRs, fixed VMX opcodes, and memory-only encodings such as `vmclear`/`vmxon`.
- Dependencies: X86-64 MC encoder, especially for register extension and qword VMCS transfer forms.
- Integration role: protects the assembler interface used by 64-bit hypervisor/runtime code where exact opcode and operand-width selection is critical.
- Risks/study notes: strong on structural encoding; no coverage of invalid privilege/mode cases since MC tests stop at assembly.
