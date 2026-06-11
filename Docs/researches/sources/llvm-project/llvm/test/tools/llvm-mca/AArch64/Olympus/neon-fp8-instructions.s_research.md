# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/neon-fp8-instructions.s

Source group: `group-007056-060da90a8ddf`
Grouped report: `Docs/researches/groups/group-007056-060da90a8ddf_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/neon-fp8-instructions.s`
This file is an Olympus `-instruction-tables` test for NEON FP8/BF8-related conversion, dot-product, and fused multiply-accumulate instructions. It is effectively a coverage matrix for newly modeled FP8-family encodings.

Important instruction groups:
- FP8/BF8 widening converts: `f1cvtl`, `f2cvtl`, `f1cvtl2`, `f2cvtl2`, `bf1cvtl`, `bf2cvtl`, `bf1cvtl2`, `bf2cvtl2`.
- Narrowing converts: `fcvtn`, `fcvtn2` across half/single-precision source shapes.
- FP8 dot products: `fdot` in vector-vector and indexed-lane forms.
- FP8 fused multiply-add families: `fmlalb`, `fmlalt`, `fmlallbb/bt/tb/tt`, including indexed scalar-lane forms.

What the checks assert:
- Convert ops mostly model as `1` uOp, latency `4`, throughput `0.50`; `fcvtn` from `s` sources is faster at latency `3`, throughput `0.25`.
- `fdot` and all `fmlal*` forms model as `1` uOp, latency `4`, throughput `0.17`.
- Resource pressure is almost entirely on vector units `V0-V3` and `V45`; no load/store units are used in the resource tables.

Integration role:
- This is scheduler/resource-model coverage for Olympus FP8/BF8 NEON instructions, likely important for keeping new ISA support aligned with `llvm-mca` expectations.

Risks and study notes:
- The instruction table marks `MayLoad` for these register-register instructions in the checks as written; if that is unintended in the backend model, this test would preserve the mistake.
- The file is valuable as an opcode inventory: it covers both full-vector and lane-indexed variants, which are easy to omit from backend modeling.
- For study, compare the two timing classes: conversion ops (`0.50`/`0.25`) versus dot/FMA-style ops (`0.17`).
