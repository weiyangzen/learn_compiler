# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvcp.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvcp.s`
Purpose: Positive assembly/disassembly/feature-gate coverage for the SiFive custom vector coprocessor interface instruction family.
Important symbols/configuration: Enabled with `+v,+xsfvcp`; covers scalar/control forms (`sf.vc.x`, `sf.vc.i`), vector-source forms (`sf.vc.vv`, `sf.vc.xv`, `sf.vc.iv`, `sf.vc.fv`), vector-destination variants (`sf.vc.vvv`, `sf.vc.vvw`, and `sf.vc.v.*` families). Immediate fields are shown in canonical decimal disassembly.
Dependencies/integration: Exercises LLVM MC encoding tables, objdump disassembly, and missing-extension diagnostics for `XSfvcp`. Also checks both 32- and 64-bit triples for identical instruction behavior.
Risks/study notes: Naming is dense: plain `sf.vc.*` and `sf.vc.v.*` are distinct opcode groups. Useful for studying how custom opcodes encode scalar immediates, GPR/FPR operands, and vector group outputs.
