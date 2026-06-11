# Research: sources/llvm-project/llvm/test/MC/RISCV/function-call.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/function-call.s`
- Purpose: positive lowering and relocation test for the `call` pseudo-instruction.
- Important symbols/config: `call foo` emits `R_RISCV_CALL_PLT` plus `auipc ra`/`jalr ra`; explicit destination register form `call a0, foo` is also covered. Names colliding with registers/CSRs (`zero`, `f1`, `ra`, `mstatus`) must still be treated as symbols.
- Dependencies/integration: ties parser symbol resolution to pseudo lowering and relocation kind selection.
- Risks/study notes: the `foo@plt` cases show that `@plt` is accepted but normalizes to the same `R_RISCV_CALL_PLT` path.
