# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/XiangShan/load-to-alu.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/XiangShan/load-to-alu.s`
- Purpose: focused XiangShan load-to-integer-ALU bypass test.
- Important symbols/config: `ld a1, 0(a0)` immediately feeds `addi a2, a1, 1`; timeline is enabled to prove the dependent add waits exactly through the load latency window.
- Dependencies/integration: uses `XS2LD` for the load and `XS2ALU` for the add; integrates as a minimal reproducer for one specific bypass path.
- Risks/study notes: the key contract is load latency `5` and dependent add issue after a 4-cycle wait, reflected in the timeline and average wait table. Because only one producer-consumer pair is present, it isolates bypass timing cleanly.
