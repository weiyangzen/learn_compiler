# Research: sources/llvm-project/llvm/test/MC/Disassembler/AArch64/armv8.6a-amvs.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/Disassembler/AArch64/armv8.6a-amvs.s`
Purpose: disassembler test for AArch64 AMVS system-register names under `+amvs`/`+v8.6a`, with fallback generic `S<op>` names when the feature is absent. Important content is raw encodings for `AMCG1IDR_EL0` and `AMEVCNTVOFF*`; integration is feature-gated system-register name tables, with risk around silently changing pretty names.
