# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/set-reg-init-check.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/set-reg-init-check.s`
Purpose: checks emitted initialization code for RISC-V floating-point registers in object disassembly. Important bits: `FADD_D` with `+d` should cause `li x30, 0x0` followed by `fcvt.d.w` into an F register. Dependencies/integration: validates register setup lowering rather than benchmark YAML. Risks/study notes: simple, architecture-specific equivalent of AArch64’s large init test.
