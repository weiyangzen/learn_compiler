# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/multi-instr-target.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/multi-instr-target.s`
Purpose: tests multi-instruction target reconstruction for `auipc`/`jalr` pairs, including invalidation when the target register is clobbered or a terminator intervenes. Key labels are numbered locals `1:`/`2:` and symbol `bar`. Integration role is stateful operand symbolization across instruction streams; risk is stale register-tracking.
