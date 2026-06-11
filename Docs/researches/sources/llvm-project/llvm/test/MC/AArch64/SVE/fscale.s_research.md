# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fscale.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fscale.s`
Purpose: positive encode/decode and MOVPRFX tests for predicated `fscale`. Important symbols: `.h/.s/.d` tied forms with exact bytes and feature gating. Integration role: regression coverage for tied predicated arithmetic encodings. Risks/study notes: if dest/source tie rules change, both this file and its diagnostics sibling need attention.
