# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N2-forwarding.s

Source group: `group-007036-e7eeed7106ae`
Grouped report: `Docs/researches/groups/group-007036-e7eeed7106ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N2-forwarding.s`
- Purpose: timeline-based forwarding/dependency test for many N2 instruction classes, using inline code regions instead of an external input file.
- Important configuration: `RUN:` invokes `llvm-mca` with `--timeline`, `--timeline-max-iterations=2`, `--instruction-info=0`, `--resource-pressure=0`, plus `-mattr=+sve2-aes,+sve2-sha3,+sve2-sm4`; regions are delimited by `# LLVM-MCA-BEGIN/END` labels such as `madd`, `fmadd`, `bfdot`, and many `Z ...` SVE cases.
- Important symbols/results: visible regions `[0]` through `[42]` cover integer MACs (`madd`, `smaddl`), FP MACs (`fmadd`, `fmla`, `fmlal`, `fcmla`), AdvSIMD/SVE dot and matrix ops (`sdot`, `smmla`, `bfdot`, `bfmmla`, `bfmlalb`), CRC, and many SVE predicated forms. Each block asserts total cycles, total uOps, block reciprocal throughput, per-instruction timeline strings, and average scheduler wait times. The common pattern is a producer op followed by dependent and non-dependent consumers, with the final consumer usually reusing the just-written destination to expose forwarding latency.
- Dependencies/integration role: this is a deeper scheduler validation than the instruction-table tests. It checks that the N2 model’s dependency edges and forwarding behavior produce stable execution timelines, not just stable nominal latency numbers.
- Risks/study notes: extremely brittle because it locks exact timelines, queue waits, and block throughput. Small model changes will cascade across many assertions. SVE regions with `500` uOps for `400` instructions are especially useful study material because they show multi-uOp behavior for some predicated/vector forms even when the source code is short.
