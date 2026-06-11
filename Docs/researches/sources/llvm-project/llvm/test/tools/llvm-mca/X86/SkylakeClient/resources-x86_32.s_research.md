# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-x86_32.s

Source group: `group-007146-98ada44e7226`
Grouped report: `Docs/researches/groups/group-007146-98ada44e7226_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-x86_32.s`
- Purpose: 32-bit-only Skylake `llvm-mca` regression for obsolete/rare x86 instructions such as `aaa`, `aad`, `aam`, `aas`, `daa`, `das`, `into`, `salc`, plus `bound` and `leave`.
- Important configuration: unlike the other files, this uses `-mtriple=i686-unknown-unknown -mcpu=skylake`; that makes the file specifically about 32-bit decoding/scheduling visibility on a modern microarchitecture model.
- Important symbols/patterns: most legacy instructions are modeled with placeholder-like extreme costs (`1` uOp, `100` latency, `0.25` throughput), suggesting “supported but not deeply modeled.” `bound` and `into` are marked with side effects (`U`). `leave` is the only instruction here with a more structured decomposition (`3` uOps, `MayLoad` set), and `salc` is side-effecting with very low modeled latency.
- Dependencies: depends on 32-bit assembler parsing, MC instruction definitions for deprecated opcodes, and whatever conservative scheduling entries LLVM provides for them on Skylake.
- Integration role: acts as a guardrail for obscure 32-bit instructions so llvm-mca continues to emit stable tables rather than regressing on parsing, instruction availability, or basic scheduling metadata.
- Risks and study notes: this file is less about precise performance truth and more about stable handling of corner-case legacy opcodes. The repeated `100`-latency values imply approximation, so backend cleanup or deprecation work could easily invalidate these checks even without meaningful behavior changes.
