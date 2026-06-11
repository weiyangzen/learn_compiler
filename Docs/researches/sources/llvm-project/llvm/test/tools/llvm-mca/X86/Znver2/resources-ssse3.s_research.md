# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-ssse3.s

Source group: `group-007161-32c52a69de34`
Grouped report: `Docs/researches/groups/group-007161-32c52a69de34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-ssse3.s`
Purpose and integration: regression test for SSSE3 SIMD operations on Znver2 across both MMX and XMM encodings. It checks absolute-value, align, horizontal add/sub, multiply-add, rounded multiply, byte-shuffle, and sign operations.

Important symbols/configuration: instruction families include `pabs*`, `palignr`, `phadd*`, `phsub*`, `pmaddubsw`, `pmulhrsw`, `pshufb`, and `psign*`; each appears in MMX and XMM register/memory forms. Standard `CHECK` tables verify both instruction info and resource pressure.

Dependencies: requires exact opcode rendering for both `%mm` and `%xmm` variants and Znver2 resource naming from `llvm-mca`.

Risks and study notes: this file is valuable for comparing MMX and XMM modeling side by side; many pairs share identical costs, suggesting common backend scheduling classes. Horizontal ops again show no explicit resource breakdown despite nontrivial latency, while `pmaddubsw`/`pmulhrsw` concentrate on `Zn2FPU0`, and `pshufb` uses the FPU1/FPU2 mix instead of integer ALUs.
