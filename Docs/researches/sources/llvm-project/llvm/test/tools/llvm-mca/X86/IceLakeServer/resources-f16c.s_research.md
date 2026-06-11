# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-f16c.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-f16c.s`
Purpose: scheduler regression for F16C conversions. Important coverage: `vcvtph2ps` XMM->XMM and XMM->YMM loads/non-loads, plus `vcvtps2ph` XMM/YMM to register and memory destinations; stores are 4 uOps with `MayStore`, while reg-dest conversions are 2 uOps. Dependencies/integration: checks conversion-specific scheduler entries and the distinction between load-fed and store-producing ops. Risks/study notes: width matters more for latency than throughput here; the store forms also touch extra store resources beyond the pure-convert Port5-heavy register forms.
