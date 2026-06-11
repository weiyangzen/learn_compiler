# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vpopcntdqvl.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vpopcntdqvl.s`
Purpose: AVX-512VL popcount coverage for XMM and YMM `vpopcntd/q`, again spanning plain, memory, broadcast, masked, and zero-masked forms. Key width-specific detail is memory latency: XMM loads are 7 cycles, YMM loads 8 cycles, while all register forms remain `1 uOp / 1 cyc / 0.50 RT`. Dependencies are the same generic scheduler tables and exact FileCheck text. Study note: this is a clean example of VL tests where width affects only load latency, not compute throughput or masking cost.
