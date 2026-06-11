# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-x86_32.s

Source group: `group-007098-c0768afe06f9`
Grouped report: `Docs/researches/groups/group-007098-c0768afe06f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-x86_32.s`
Purpose: Broadwell instruction-table test for obscure or legacy 32-bit-only x86 instructions.

Important configuration/symbols:
- `RUN: llvm-mca -mtriple=i686-unknown-unknown -mcpu=broadwell -instruction-tables`
- Instructions covered: `aaa`, `aad`, `aam`, `aas`, `bound`, `daa`, `das`, `into`, `leave`, `salc`.

Dependencies/integration:
- Depends on 32-bit asm parsing, Broadwell MCA modeling, and `FileCheck`.
- Serves as a regression guard for fallback/legacy instruction metadata that normal codegen rarely exercises.

Risks:
- Many entries are modeled with latency `100` and throughput `0.25`, which looks like conservative placeholder behavior rather than refined performance data.
- `bound` and `into` are marked with side effects (`U`); accidental model changes could silently affect analyzer behavior for exceptional instructions.

Study notes:
- `leave` is the only instruction here with realistic decomposition: 3 uOps, load, 7-cycle latency.
- Resource pressure is mostly symmetric on `BWPort0/1/5/6`, reflecting generic fallback modeling for the legacy ops.
