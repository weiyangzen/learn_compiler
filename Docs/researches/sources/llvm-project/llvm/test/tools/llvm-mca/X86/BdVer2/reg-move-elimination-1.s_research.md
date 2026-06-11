# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-1.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-1.s`
Purpose: checks rename-stage move elimination in a simple AVX chain: zero `xmm0`, copy to `xmm1`, then consume it. Important config is `-register-file-stats`; the file expects no extra integer mappings, 6 FPU mappings total, and a zero-latency `vxorps`. Integration role is baseline vector move-elimination coverage; risk is that `vmovaps` still appears as a real 1-uop op in the report, so the model is only partially “eliminating” it.
