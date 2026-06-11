# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-x86_32.s

Source group: `group-007133-1d7ca33e2984`
Grouped report: `Docs/researches/groups/group-007133-1d7ca33e2984_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-x86_32.s`
- Purpose: 32-bit-only Sandy Bridge coverage for legacy or obscure x86 instructions that do not appear in the 64-bit sweep.
- Important configuration: switches the triple to `i686-unknown-unknown`; still uses `-mcpu=sandybridge -instruction-tables`.
- Important symbols/data: covers BCD/ASCII adjust instructions (`aaa`, `aad`, `aam`, `aas`, `daa`, `das`), `bound`, `into`, `leave`, and `salc`.
- Dependencies: backend decoding/printing for legacy 32-bit instructions and `llvm-mca`’s fallback modeling for largely obsolete operations.
- Integration role: acts as a guardrail for old ISA corners that may otherwise regress silently when X86 scheduling or asm printing changes.
- Risks: many of these instructions are effectively assigned placeholder-like high latency (`100`) and low throughput, so the test is more about stability than measured realism. `bound` and `into` are marked side-effecting/`U`, making textual classification part of the contract.
- Study notes: this file is intentionally small and skewed toward rare instructions. `leave` is the only instruction here with a more structured load/use profile; most others are treated as slow or exceptional legacy ops.
