# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-1.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-1.s`
Tests rename-stage elimination around SSE: `xorps %xmm0,%xmm0` is a zero idiom, `movaps %xmm0,%xmm1` is the move of interest, and `addps` consumes the renamed value. Important checks are zero resource pressure for the `xorps` and low register-file mapping growth; study note: this is the minimal XMM move-elimination example.
