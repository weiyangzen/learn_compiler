# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sse2.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sse2.s`
Purpose: very broad Znver4 regression suite for SSE2 and related MMX/XMM integer-vector instructions, including FP double ops, conversions, fences, cache ops, scalar/vector moves, integer packed ops, shuffles, shifts, and sqrt/div.

Important symbols/configuration: covers `addpd/addsd`, `and*pd`, `clflush`, `cmppd/cmpsd`, `comisd/ucomisd`, many conversion families, `divpd/divsd`, `lfence/mfence`, `mov*` variants including non-temporal stores, packed integer arithmetic/compare/multiply/shuffle/shift/unpack ops, and `sqrtpd/sqrtsd`. Immediate compare `$0` again canonicalizes to `cmpeq*`.

Dependencies/integration: this is a major scheduler-model surface for Znver4, stressing ALU, FP, AGU, LSU, load, and store resources. It also depends on `llvm-mca` preserving canonicalized assembly spellings.

Observed model behavior: many simple register moves are zero-latency copies (`movapd/movdqa/movdqu/movupd`) or cheap 1-uOp ops. FP div/sqrt are among the most expensive instructions in the file. Memory forms usually add `MayLoad` and pressure on `Zn4FP45` plus load/LSU resources. Special ops stand out: `clflush` is side-effecting with AGU/LSU/load usage, `lfence` and `mfence` use extreme serialized placeholder costs, non-temporal integer stores (`movntil/movntiq`) use AGUs plus both store pipes.

Risks/study notes: this file is an integration stress test for the entire SSE2/packed-integer model and will be noisy under any scheduling retune. It is also a useful reference for where XMM integer ops are modeled on FP resources versus ALUs.
