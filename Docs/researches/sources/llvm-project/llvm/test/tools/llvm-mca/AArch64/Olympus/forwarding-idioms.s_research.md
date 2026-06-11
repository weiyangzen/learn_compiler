# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/forwarding-idioms.s

Source group: `group-007056-060da90a8ddf`
Grouped report: `Docs/researches/groups/group-007056-060da90a8ddf_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/forwarding-idioms.s`
This is the largest research-oriented backend test in the set. It uses many `LLVM-MCA-BEGIN/END` regions plus `--timeline` to measure forwarding/dependency behavior for accumulate-style idioms on Olympus across scalar integer, scalar FP, NEON, and SVE forms.

Visible organization:
- Scalar integer: `madd`, `smaddl`, `crc32b`.
- Scalar FP: `fmadd`.
- NEON vector families: `saba`, `sdot`, `smmla`, `mla`, `sqrdmlah`, `smlal2`, `sadalp`, `ssra`, `fcmla`, `fmla`, `fmlal`, `bfdot`, `bfmmla`, `bfmlalb`, `fdot`.
- SVE `z` families mirror many NEON cases, including predicated forms such as `fmla z0.d, p0/m, ...` and indexed forms such as `fcmla z0.s, z1.s, z2.s[1], 90`.

What the checks encode:
- Each region is built as a dependency chain where the destination is reused, so the timeline exposes forwarding distance and queue wait.
- Metrics vary by idiom family:
  - Integer `madd`/`smaddl`: `603` cycles / `400` instructions / throughput `2.0`.
  - FP fused ops like `fmadd`/`fmla`: much longer chains (`1803` cycles for 600 instructions).
  - BF16/FP8 matrix-like ops (`bfdot`, `bfmmla`) are especially expensive; `bfmmla` reaches `1903` cycles for 400 instructions.
  - Many SVE accumulate idioms land in consistent clusters: `1203`, `1303`, `1503`, or `1803` total cycles depending on operation width/type.

Dependencies and integration role:
- Depends on `llvm-mca` region parsing, Olympus scheduler data, and auto-generated `FileCheck` timelines.
- Acts as a backend contract for operand forwarding assumptions, especially “accumulator as dest and source” patterns that materially affect throughput modeling.

Risks and study notes:
- The file is intentionally repetitive; comparison across analogous NEON/SVE regions is the main point.
- It contains duplicate region labels/op families in places (`bfdot` appears more than once in distinct contexts), which is useful coverage but harder to scan manually.
- Because the checks are timeline-based, even small latency/resource tweaks will cause large diffs.
- Best study path is by latency cluster: integer MACs, standard FP FMA, vector dot/accumulate, then BF16/FP8-heavy ops.
