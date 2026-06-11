# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-statistical-profiling.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-statistical-profiling.s`
- Purpose: MC regression for Armv9.6-A statistical profiling system registers, validating `msr`/`mrs` parsing, printed names, encodings, and disassembly round-trip.
- Important symbols/configuration: covers `PMBMAR_EL1`, `PMBSR_EL12`, `PMBSR_EL2`, `PMBSR_EL3`; uses `CHECK-INST`, `CHECK-ENCODING`, and `CHECK-UNKNOWN`.
- Dependencies: `llvm-mc -triple=aarch64`, `llvm-objdump -d`, `FileCheck`, plus a re-disassembly pipeline through `sed` and `llvm-mc -disassemble`.
- Integration role: locks the assembler/disassembler mapping for new sysreg names and their exact op encodings.
- Risks/study notes: only happy-path coverage; no feature gating or invalid-operand diagnostics here. `CHECK-UNKNOWN` still expects named disassembly, so this is mainly an alias/encoding regression test rather than unknown-decoding coverage.
