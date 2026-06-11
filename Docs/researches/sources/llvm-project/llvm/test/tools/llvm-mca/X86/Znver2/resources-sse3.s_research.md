# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse3.s

Source group: `group-007161-32c52a69de34`
Grouped report: `Docs/researches/groups/group-007161-32c52a69de34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse3.s`
Purpose and integration: regression coverage for the small SSE3 instruction subset on Znver2. It verifies that horizontal arithmetic, duplicate-load helpers, `lddqu`, and privileged-ish wait/monitor instructions are modeled and printed as expected.

Important symbols/configuration: instructions include `addsub*`, `hadd*`, `hsub*`, `lddqu`, `movddup`, `movshdup`, `movsldup`, `monitor`, and `mwait`. The same `CHECK` tables assert instruction info and per-resource pressure.

Dependencies: depends on `llvm-mca` with `-mcpu=znver2` and on FileCheck matching the exact side-effect flags for `monitor`/`mwait`.

Risks and study notes: `monitor` and `mwait` are modeled with large placeholder latencies and side effects, so they are mainly existence/flag checks. Horizontal ops (`hadd*`, `hsub*`) are notable because they have worse latency/throughput than plain add/sub but show no explicit resource attribution in the printed table, which makes this file useful for spotting modeling gaps or intentionally opaque resource assignments.
