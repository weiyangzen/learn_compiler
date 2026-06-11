# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcibi-relocations.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcibi-relocations.s`
Relocation test for `Xqcibi` section-local, external, undefined, and cross-section branch targets. With `.option exact`, same-section resolvable branches stay direct while unresolved or nonlocal cases emit `R_RISCV_BRANCH` or vendor `R_RISCV_QC_E_BRANCH`; with `.option noexact`, the assembler is allowed to synthesize long jumps and the relocation shape changes to `R_RISCV_JAL` plus `R_RISCV_RELAX`. Integration role is proving symbol-resolution policy across exact/relaxed modes. Risk: this depends on assembler long-branch heuristics; study note: `.option exact` is the key switch preventing auto-rewrite into inverted-branch + jump sequences.
