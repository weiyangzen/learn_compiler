# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-forwarding.s

Source group: `group-007046-bfe362bd1e8c`
Grouped report: `Docs/researches/groups/group-007046-bfe362bd1e8c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-forwarding.s`
Purpose: large forwarding/bypass regression suite for Neoverse-V2, using short dependent instruction chains to verify modeled read-after-write timing across integer, FP, NEON, SVE/SVE2, BF16, dot-product, CRC, and complex-number instructions.

Important symbols/configuration: many `LLVM-MCA-BEGIN/END` regions, each built as a seed producer plus dependent consumers, usually ending with a self-dependent form like `... v0, v0, ...` or `... x0, ..., x0`. `RUN` enables `--timeline`, disables instruction/resource summaries, limits iterations to `2`, and turns on `+sve2-aes,+sve2-sha3,+sve2-sm4`.

Dependencies/integration role: depends on inline test code and the Neoverse-V2 scheduler/bypass model. This is the main regression surface for forwarding behavior rather than raw standalone instruction cost.

Risks/study notes: this is the most brittle file in the set; a tiny latency or bypass change updates many timeline lines and wait-time assertions. The regions are organized by family: integer MAC (`madd`, `smaddl`), FP MAC (`fmadd`, `fmla`, `fmlal`), NEON integer/complex/BF16, CRC, then SVE/SVE2 analogues. Visible trends: simple integer chains (`madd`, `smaddl`, `crc32b`) run with block throughput `3.0`; dot/matrix ops like `sdot`/`smmla` reach `0.8`; wider/complex ops like `bfmmla`, `cmla z0.d`, `mla z0.d`, and `sqrdmlah z0.d` stretch to `1803-1903` total cycles. Many SVE regions show `500` uOps for `400` instructions, indicating higher modeled micro-op cost than the NEON counterparts.
