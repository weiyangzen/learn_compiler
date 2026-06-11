# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-cmov.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-cmov.s`
- Purpose: regression test for Broadwell `llvm-mca` modeling of `cmov` across 16 condition codes, three operand widths (`w/l/q`), and register-vs-memory sources.
- Important symbols/configuration: `RUN: llvm-mca -mtriple=x86_64-unknown-unknown -mcpu=broadwell -instruction-tables`; checks cover `#uOps`, latency, reciprocal throughput, load/store flags, and per-port pressure for `BWPort0/1/2/3/5/6`.
- Dependencies/integration: depends on `llvm-mca`, `FileCheck`, and Broadwell scheduling/resource tables; integrates as a generated golden test that validates both mnemonic normalization and microarchitectural accounting.
- Risks: `cmovbe*`/`cmova*` are modeled differently from most other conditions (extra uOp/latency), so backend rule changes can easily invalidate only those rows; memory forms also verify load-port usage and longer latency.
- Study notes: useful for learning how condition aliases collapse to the same backend pattern across widths, while memory variants consistently add load pressure on ports 2/3.
