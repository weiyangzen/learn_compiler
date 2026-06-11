# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-sse-xmm.s

Source group: `group-007165-ae88be2d940b`
Grouped report: `Docs/researches/groups/group-007165-ae88be2d940b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-sse-xmm.s`
- Purpose: verifies full move elimination for XMM register-to-register copies across six SSE encodings: `movaps`, `movups`, `movapd`, `movupd`, `movdqa`, `movdqu`.
- Important configuration: six `LLVM-MCA` regions, each a 16-instruction ring over `%xmm0`..`%xmm15`; `RUN` uses `-iterations=1000 -timeline -register-file-stats`.
- Key expectations: every form is `1` uOp, latency `0`, throughput `0.17`; `Zn3FpPRF` shows `16000` optimizable moves and `16000` eliminated with zero mappings created and zero resource pressure.
- Integration role: guards that aligned vs unaligned and float vs integer mnemonic variants all hit the same rename-elimination path in the Znver3 model.
- Risks/study notes: this is a large generated oracle with duplicated checks, so harmless formatting/model changes will be noisy; only register forms are covered, so it does not say anything about load-folded or store forms.
