# Research: sources/systemtap/runtime/unwind/riscv.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/unwind/riscv.h`
- Purpose: RISC-V-specific unwind register mapping.
- Important symbols: `UNW_REGISTER_INFO` covers `epc`, return address, stack pointer, saved/temporary/argument regs; default frame init.
- Dependencies/config: depends on RISC-V `pt_regs`.
- Integration role: architecture binding for generic unwinder.
- Risks/study notes: comments still mention return register `regs[31]`, which is generic/copy-pasted and not literally this layout.
