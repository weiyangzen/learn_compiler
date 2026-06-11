# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-sse3.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-sse3.s`
- Purpose: SLM regression for SSE3 horizontal/addsub instructions, `lddqu`, duplication moves, and `monitor`/`mwait`.
- Important configuration: both register and memory forms for arithmetic and duplication ops; `monitor` and `mwait` are included as special side-effecting/system instructions.
- Important symbols/data: `addsubpd/addsubps` are modest-cost, while `hadd*`/`hsub*` are much heavier (`4`/`5` uOps, throughput `6.00`); `lddqu` is modeled as a simple load; `monitor` and `mwait` are given latency `100` and marked side-effecting.
- Dependencies: `llvm-mca` SLM SSE3 scheduler tables and handling of monitor/mwait-class instructions.
- Integration role: validates that SSE3 horizontal ops are distinct from ordinary adds/subs and that system instructions are not accidentally treated as normal ALU work.
- Risks/study notes: `monitor` and `mwait` again use placeholder-style large latencies, so the regression value is mostly classification and resource placement. Horizontal ops are the performance-sensitive part of this file.
