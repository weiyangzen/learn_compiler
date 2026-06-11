# Research: sources/llvm-project/llvm/test/MC/RISCV/align-fill-byte-zero.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/align-fill-byte-zero.s`
Purpose: regression test for `.balign <N>, 0` on RISC-V text, ensuring zero fill is emitted literally rather than translated into NOPs. Important instructions bracket the alignment with `addi a0, a0, 0x1`; checks compare assembly output and object dump bytes. Integration role: padding semantics test for non-default fill values. Risk/study note: zeros in text become `<unknown>` disassembly, which is expected and part of the test.
