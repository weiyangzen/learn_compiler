# Research: sources/llvm-project/llvm/test/MC/RISCV/xsfmclic-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsfmclic-valid.s`
Positive CSR alias mapping test for experimental machine CLIC CSRs on both RV32 and RV64. Each CSR is assembled via symbolic and numeric forms and checked for identical encoding and symbolic disassembly, proving bidirectional mapping. Integration role is CSR decoder/pretty-printer coverage. Risk: experimental CSR numbers are unstable by nature. Study note: the file is a compact numeric reference for the machine-level SiFive CLIC CSR subset.
