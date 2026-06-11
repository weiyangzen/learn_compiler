# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/xop-super-registers-1.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/xop-super-registers-1.s`
- Purpose: timeline regression for a super-register hazard involving an XOP instruction (`vfrczpd`) writing an `xmm` subregister in the middle of a `ymm` dataflow chain.
- Important configuration: `-timeline -timeline-max-iterations=2`; checks include whole-block stats, per-instruction tables, resource pressure, timeline view, and average wait times.
- Important symbols/patterns: sequence is `vmulps ymm -> vfrczpd xmm -> vmulps ymm -> vaddps ymm ...`; the key symbol is the `xmm2` write from `vfrczpd` feeding later `ymm2` use.
- Dependencies/integration: targets `llvm-mca`’s register dependency / partial-register tracking for AVX+XOP interactions, not just port modeling.
- Risks: this is sensitive to super-register merge semantics; if `llvm-mca` ignores the `xmm` to `ymm` overlap, the later `vmulps` would issue too early and the timeline would shrink.
- Study notes: the checked timeline shows long retire delay for `vfrczpd` and higher scheduler wait on the following `vmulps`, demonstrating that the partial-register write is intentionally treated as a dependency bottleneck.
