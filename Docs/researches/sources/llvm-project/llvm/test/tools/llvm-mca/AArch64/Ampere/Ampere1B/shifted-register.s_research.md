# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Ampere/Ampere1B/shifted-register.s

Source group: `group-007008-08d352eee254`
Grouped report: `Docs/researches/groups/group-007008-08d352eee254_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Ampere/Ampere1B/shifted-register.s`

- Purpose: targeted Ampere1B scheduler test for shifted-register arithmetic forms, especially whether shift variants and flag-setting variants are modeled differently.
- Important configuration: `RUN: llvm-mca -march=aarch64 -mcpu=ampere1b -resource-pressure=false < %s | FileCheck %s`. This limits output to aggregate stats and per-instruction timing/uOp info, skipping resource-pressure tables.
- Important symbols/data: four instructions cover `add/sub/adds/subs` with `lsl/lsr/asr`. The checks show `add w0, w1, w2, lsl #0` is canonicalized to plain `add w0, w1, w2`. Non-flag-setting `add/sub` are 1 uOp, latency 1, throughput 0.25; flag-setting `adds/subs` cost 2 uOps, latency 2, throughput 0.50.
- Dependencies/integration role: depends on `llvm-mca`, AArch64 MC parsing/printing, and Ampere1B scheduling definitions. It acts as a small regression test for instruction lowering/canonical printing and for the extra cost of NZCV-producing forms.
- Risks: because the check matches printed assembly, harmless canonicalization changes can fail the test; the coverage is intentionally narrow and would not catch differences between other shift amounts or opcodes.
- Study notes: the key modeling takeaway is that on Ampere1B, producing flags is modeled as materially more expensive than equivalent non-flag-setting arithmetic, while a zero left shift is treated as syntactic sugar.
