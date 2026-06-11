# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/clear-super-register-2.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/clear-super-register-2.s`
- Purpose: verifies AVX/XMM partial-register clearing behavior: a later `vaddps %xmm...,%xmm3` should kill the earlier long-latency `vdivps` definition of `ymm3`, so downstream consumers of `ymm3` do not wait for the divide.
- Important configuration: same timeline-heavy BdVer2 setup as the previous file, with extensive comments documenting the intended rename behavior and the throughput rationale.
- Important symbols/data: one `vdivps %ymm0,%ymm1,%ymm3`, one `vaddps %xmm0,%xmm1,%xmm3`, a long chain of `vaddps %ymm3,%ymm1,%ymm4`, and a final `vandps %xmm4,%xmm1,%xmm0`. Checks expect block throughput `24.5`, with the divide expensive but overlapped.
- Dependencies/integration: tests `llvm-mca`’s understanding that an XMM destination implicitly clears the upper half of the corresponding YMM register, breaking WAW/RAW chains against the older wider definition.
- Risks: highly semantic and architecture-specific; if the model mishandles XMM-to-YMM zeroing, all downstream `vaddps` timings collapse into false dependence on the divide. The large repeated chain magnifies any single dependency bug.
- Study notes: this is less about exact divider latency than about proving independence. The first `vaddps %xmm..., %xmm3` is the crucial event; the later `vaddps %ymm3,...` instructions are the evidence that the kill propagated.
