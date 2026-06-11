# Research: sources/llvm-project/llvm/test/MC/X86/VTX-32.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/VTX-32.s`
- Purpose: 32-bit MC encoding coverage for Intel VMX instructions.
- Important coverage: descriptor-based invalidation (`invept`, `invvpid`), VMCS pointer/state ops (`vmclear`, `vmptrld`, `vmptrst`, `vmxon`), control transfers (`vmcall`, `vmlaunch`, `vmresume`, `vmxoff`), and register/memory transfer ops (`vmreadl`, `vmwritel`).
- Configuration/details: exercises fixed opcodes, ModRM opcode extensions, memory-only operands, and register-vs-memory forms for `vmreadl`/`vmwritel`; also includes both positive and negative large displacements.
- Dependencies: relies on X86 MC support for VMX system instructions, including specialized operand constraints and 32-bit addressing.
- Integration role: important for low-level system software and hypervisor tooling; these instructions are easy to break because they sit outside common compiler code paths.
- Risks/study notes: one `vmxon` check line is visibly truncated before a corrected duplicate appears, so the file also reflects historical fragility in hand-written FileCheck expectations.
