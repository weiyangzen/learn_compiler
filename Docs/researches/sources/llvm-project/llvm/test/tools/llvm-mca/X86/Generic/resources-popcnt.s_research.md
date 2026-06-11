# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-popcnt.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-popcnt.s`
Purpose: scalar `popcnt` test for 16/32/64-bit register and memory forms. Important data: register forms are `1 uOp / 3 cyc / 1.00 RT`, memory forms `2 uOps / 9 cyc`, all mapped to SBPort1 with standard load-port use for memory. Integration role: provides the scalar counterpart to `vpopcnt*` tests and verifies canonical mnemonic suffixes. Study note: compared with `lzcnt` and `tzcnt`, the only visible difference here is the extra cycle of memory latency.
