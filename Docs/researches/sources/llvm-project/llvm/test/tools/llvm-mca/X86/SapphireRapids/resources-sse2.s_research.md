# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse2.s

Source group: `group-007142-2bfdafcd12ea`
Grouped report: `Docs/researches/groups/group-007142-2bfdafcd12ea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse2.s`
Purpose: broad Sapphire Rapids resource-model regression for SSE2, covering FP double-precision ops, scalar conversions, integer/SIMD pack/unpack/shift/arithmetic instructions, cache-management/fence ops, and MMX/XMM interop.

Important symbols/configuration: same `llvm-mca`/`FileCheck` harness as SSE1, still on `x86_64-unknown-unknown`. The file exercises a very wide opcode surface: `clflush`, `lfence`, `mfence`, `maskmovdqu`, non-temporal stores (`movnt*`), XMM/MMX transfer ops (`movdq2q`, `movq2dq`), many vector shifts with immediate/register/memory forms, and both packed/scalar FP compares/conversions.

Dependencies/integration role: validates that the Sapphire Rapids X86 scheduling model emits stable instruction metrics for legacy SSE2 forms and distinguishes register, load, and store variants correctly. It is an ABI/tooling-relevant check because instruction-table output is what `llvm-mca` exposes to users.

Risks: this is one of the densest tables, so small backend scheduling changes will create large diffs; fence/cache ops (`clflush`, `lfence`, `mfence`, `maskmovdqu`) have side-effect annotations and unusual port usage; MMX/XMM crossover instructions are easy to model inconsistently. The file also encodes notable “special” costs such as zero-uop register-register aligned/unaligned moves and very large non-temporal-store latencies.

Study notes: load forms nearly always add one uop and port `02/03/10` pressure; plain packed integer ALU ops are usually cheap (`1` uop, low latency), while horizontal/convert/div/sqrt classes are the expensive cases; variable-count shifts (`pslld %xmm0,%xmm2`, etc.) cost more than immediate shifts; `movapd/movdqa/movdqu/movupd` reg-reg moves are modeled as renames.
