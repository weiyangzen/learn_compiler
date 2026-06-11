# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w-sve-only.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w-sve-only.s`
SVE-only regression for `ld1w` forms unavailable in SME/streaming mode. It emphasizes scalar+vector address generation for both `.s` and `.d` destinations and vector+immediate forms, with exact bytes and `<unknown>` disassembly checks acting as ABI-relevant guardrails for MC encoding.
