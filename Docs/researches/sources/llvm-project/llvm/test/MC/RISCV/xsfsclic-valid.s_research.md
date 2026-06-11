# Research: sources/llvm-project/llvm/test/MC/RISCV/xsfsclic-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsfsclic-valid.s`
Positive mapping test for supervisor CLIC CSRs on RV32 and RV64. It checks symbolic and numeric assembly/disassembly equivalence for `sf.stvt`, `sf.snxti`, `sf.sintstatus`, `sf.sscratchcsw`, and `sf.sscratchcswl`. Integration role is CSR alias table coverage for the supervisor subset. Risk: like the machine version, this depends on experimental CSR assignments staying fixed. Study note: the paired symbolic/numeric checks are the key pattern across all CSR-extension files.
