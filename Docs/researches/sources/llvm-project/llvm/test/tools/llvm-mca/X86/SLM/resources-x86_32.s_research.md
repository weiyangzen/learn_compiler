# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-x86_32.s

Source group: `group-007131-0c199f9afded`
Grouped report: `Docs/researches/groups/group-007131-0c199f9afded_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-x86_32.s`
- Purpose: 32-bit Silvermont test for legacy/obsolete x86 instructions that do not appear in normal compiler output but still need stable modeling.
- Important configuration: `-mtriple=i686-unknown-unknown -mcpu=slm -instruction-tables`; unlike most other SLM files, this one explicitly switches to 32-bit mode.
- Important symbols/data: corpus includes `aaa/aad/aam/aas`, `bound`, `daa/das`, `into`, `leave`, and `salc`. Expected tables emphasize `HasSideEffects (U)` and the common 100-cycle sentinel latency.
- Dependencies/integration: depends on 32-bit-only instruction decoding/printing and the SLM model’s fallback behavior for obscure instructions.
- Integration role: documents which instructions are modeled as side-effecting/unsupported-style operations and which still have concrete execution resources (`leave`, `salc`).
- Risks: many entries use the 100-cycle placeholder latency and sometimes `U`, so the file is partly checking conservative modeling rather than measured microarchitecture detail. Any change in how llvm-mca flags “unmodeled but accepted” instructions will ripple here.
- Study notes: almost everything is single-uop with latency `100`, effectively a sentinel for special/legacy behavior. `leave` is the only clearly normal instruction here: 1-cycle latency, load-only, throughput 0.5. This file is mainly about coverage of architectural oddities.
