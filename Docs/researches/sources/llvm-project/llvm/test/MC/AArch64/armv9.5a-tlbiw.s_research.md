# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-tlbiw.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-tlbiw.s`
Feature-gated TLBI test for `VMALLWS2E1` and its `IS/OS/nXS` variants under `+tlbiw`, with raw `sys` fallback when disabled. The file’s role is verifying that newly named TLBI ops map correctly to system instruction encodings and carry the right feature predicate.
