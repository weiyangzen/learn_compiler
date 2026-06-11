# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-rcpc.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-rcpc.s`
- Purpose: positive and negative coverage for RCpc loads `ldaprb`, `ldaprh`, `ldapr`.
- Important symbols/configuration: accepted with `+v8.3a`, certain CPUs, or explicit `+rcpc`; rejected under plain `+v8.2a`.
- Dependencies: `rcpc` feature and CPU feature tables; optional `#0` should print canonically as omitted.
- Integration role: verifies feature enablement pathways and exact encodings for byte/halfword/word/dword forms.
- Risks: CPU feature-table changes can invalidate acceptance expectations.
- Study notes: `ldapr` accepts both explicit `#0` and bare `[xN]`, and printer normalizes to the shorter form.
