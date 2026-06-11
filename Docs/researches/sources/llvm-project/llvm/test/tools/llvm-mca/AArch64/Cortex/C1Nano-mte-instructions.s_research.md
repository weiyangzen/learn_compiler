# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-mte-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-mte-instructions.s`
- Purpose: auto-generated regression for AArch64 Memory Tagging Extension instructions on C1 Nano, spanning arithmetic/tag-generation, tagged loads/stores, pair stores, and granule operations.
- Configuration: RUN reads `../Inputs/mte-instructions.s` with `-instruction-tables`.
- Important symbols: arithmetic/tag ops (`irg`, `addg`, `subg`, `gmi`, `subp`, `subps`) use `ALU0/1`; tagged loads/stores use `LdSt`, with `ldg` split across `Ld1` and `LdSt`, and `ldgm` much heavier on both. Side-effect marking is significant for `irg`, `subg`, `subps`, writeback store forms, `ldgm`, `stgm`, and `stzgm`.
- Integration role: checks the scheduler/resource model for FEAT_MTE instructions, including SP/ZR operand forms and pre/post-indexed addressing variants.
- Risks: large generated surface means high churn if instruction properties or resource tables change; side-effect flags are central and easy to regress. The test verifies modeled costs, not tag semantics.
- Study notes: `irg` is the standout ALU-heavy op (`Latency 4`, `RThroughput 3.00`), `ldgm` is far more expensive than `ldg`, and `st2g`/`stz2g` are modeled as doubled `LdSt` consumers relative to `stg`/`stzg`.
