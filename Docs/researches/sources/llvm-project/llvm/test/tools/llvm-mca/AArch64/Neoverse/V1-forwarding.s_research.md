# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-forwarding.s

Source group: `group-007043-9508e652ab0d`
Grouped report: `Docs/researches/groups/group-007043-9508e652ab0d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-forwarding.s`
- Purpose: forwarding/dependency regression suite for Neoverse V1 across integer, FP/SIMD, BF16, CRC, and SVE forms, using timeline output rather than instruction tables.
- Key configuration: `-mattr=+sve --instruction-info=0 --resource-pressure=0 --timeline --timeline-max-iterations=2`; each `LLVM-MCA-BEGIN/END` region isolates one producer/consumer chain.
- Important symbols/data: regions cover scalar `madd`/`smaddl`, FP `fmadd`/`fmla`/`fcmla`, vector integer MACs (`saba`, `sdot`, `smmla`, `mla`, `smlal2`, `ssra`), BF16 ops (`bfdot`, `bfmmla`, `bfmlalb`), CRC32 family, and many SVE `z` forms including predicated `mla/mad/msb`, `fcmla`, `fmla`, `bfdot`, `bfmmla`.
- Observed model: timeline wait lengths encode forwarding depth. Integer `madd`/`smaddl` chains are relatively short; FP fused chains are longer; `bfmmla` is notably deeper than `bfdot`/`bfmlalb`; SVE predicated wide ops often consume more uOps and much worse block throughput, especially `Z mla.d`/`mad.d`/`msb.d` (`800` total uOps for `400` instructions, block throughput `8.0`).
- Dependencies/integration: directly validates the V1 forwarding/scheduler model under dependency pressure, not just standalone instruction properties; SVE enablement is required for the `z` regions.
- Risks/study notes: this file is fragile because timing strings, queue waits, and exact cycle counts all depend on the microarchitectural model; when studying it, compare same-family regions to see where self-dependence on the accumulator adds extra queue time.
