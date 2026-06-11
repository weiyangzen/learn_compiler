# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvksed.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvksed.s`
- Purpose: covers SM4 vector crypto (`Zvksed`) instruction modeling.
- Important symbols/config: limited to `e32`; tests `vsm4k.vi`, `vsm4r.vv`, `vsm4r.vs` across `mf2` through `m8`; checks 3-cycle latency and LMUL-scaled throughput.
- Dependencies/integration: tied to the same P800 vector execution queue pattern as SHA/AES crypto tests.
- Risks/study notes: all three ops are modeled identically except mnemonic/opcode, so this file is mainly guarding table completeness and LMUL multiplier math.
