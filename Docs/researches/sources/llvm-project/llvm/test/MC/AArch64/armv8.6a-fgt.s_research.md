# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-fgt.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-fgt.s`
Feature-gated sysreg/disassembly test for Fine-Grained Traps registers such as `HFGRTR_EL2`, `HFGWTR_EL2`, `HDFGRTR2_EL2`, and peers. It verifies `msr`/`mrs` encodings, missing-feature sysreg errors, and fallback disassembly to raw `S<op0>_<op1>_...` names when `llvm-objdump` lacks `+fgt`. Integration role is strong: assembler, disassembler, and re-encoding stability are all covered.
