# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1h.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/stnt1h.s`
Purpose: positive coverage for non-temporal halfword stores.
Important symbols/configuration: uses `lsl #1` register offsets and tests both short and long vector-list forms.
Dependencies/integration: exercises NT store encoding and printer formatting.
Risks/study notes: no negative cases here, so parser rejection of malformed `pn` or list operands is outside this file.
