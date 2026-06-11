# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-forwarding.s

Source group: `group-007027-7b7c2089ca10`
Grouped report: `Docs/researches/groups/group-007027-7b7c2089ca10_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-forwarding.s`
- Purpose: forwarding and dependency-chain regression suite for the C1 Ultra model, using `llvm-mca` timeline output rather than just instruction tables.
- Configuration: `llvm-mca -mtriple=aarch64 -mcpu=c1-ultra -mattr=+sve --instruction-info=0 --resource-pressure=0 --timeline --timeline-max-iterations=2 < %s`; the file is partitioned with many `LLVM-MCA-BEGIN/END` regions.
- Important symbols/data: regions cover scalar integer (`madd`, `smaddl`), scalar FP (`fmadd`), NEON vector ops (`saba`, `sdot`, `smmla`, `mla`, `sqrdmlah`, `smlal2`, `sadalp`, `fcmla`, `fmla`, `fmlal`, `bfdot`, `bfmmla`, `bfmlalb`), SVE vector forms (`Z ...` blocks for arithmetic/dot/BF16/complex ops), and predicate ops (`brkn`, `sel`, `and`, `eor`, `orn`, etc.). Checks assert totals, block throughput, detailed timeline states, and average wait times for dependent vs independent uses.
- Dependencies/integration: this is the densest integration test here. It exercises the C1 Ultra scheduler, operand forwarding rules, and SVE enablement together; because inputs are inline, it directly documents which dependency patterns should incur extra queue wait or longer total cycles.
- Risks: extremely brittle to legitimate model tuning because every region locks exact cycle counts and timeline strings; failures can be noisy and hard to localize because one file covers many independent schedule classes and operand-forwarding cases.
- Study notes: use this file to understand latency hiding and forwarding asymmetry. Repeated patterns compare independent producer/consumer chains with self-dependent final instructions, making it a good map of where the model assumes bypasses exist and where full latency must be paid.
