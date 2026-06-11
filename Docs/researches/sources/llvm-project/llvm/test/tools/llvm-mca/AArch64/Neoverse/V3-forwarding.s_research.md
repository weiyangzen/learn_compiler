# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-forwarding.s

Source group: `group-007049-73f61951ae0c`
Grouped report: `Docs/researches/groups/group-007049-73f61951ae0c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-forwarding.s`
- Purpose: stress-tests forwarding/dependency behavior on Neoverse V3 across many scalar, Neon, SVE, BF16, FP16, CRC, and complex-arithmetic instructions using short dependent chains and timeline output.
- Important configuration: `llvm-mca` runs with `-mattr=+sve2-aes,+sve2-sha3,+sve2-sm4 --instruction-info=0 --resource-pressure=0 --timeline --timeline-max-iterations=2`; the file is organized into many `LLVM-MCA-BEGIN/END` regions such as `madd`, `fmadd`, `sdot`, `bfdot`, `Z fcmla ZPmZZ`, etc.
- Important symbols/data: each region uses a producer followed by one or more dependent accumulate/fused ops, then a final self-dependent form to expose forwarding latency; checks record total cycles, block throughput, per-instruction timeline traces, and queue wait times. Notable visible distinctions: scalar multiply-add chains are cheaper than FP/BF16 matrix ops; SVE predicated variants often consume 500 uOps over 400 instructions, indicating extra execution cost; BF16 matrix-style ops (`bfmmla`) have the longest chains.
- Dependencies: depends on `llvm-mca` timeline formatting, Neoverse V3 scheduling/forwarding tables, enabled SVE2 feature flags, and stable parsing of many AArch64 encodings.
- Integration role: this is the broadest behavioral regression test in the set, targeting forwarding rather than just standalone instruction cost. It likely catches model bugs that simple instruction tables cannot.
- Risks/study notes: extremely brittle due to exact cycle/timeline snapshots; because `--instruction-info=0` and `--resource-pressure=0` are disabled, the file focuses purely on scheduling behavior. The named regions are useful study anchors for comparing scalar vs Neon vs SVE forwarding depth.
