# Research: sources/llvm-project/llvm/test/MC/AMDGPU/invalid-instructions-spellcheck.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/invalid-instructions-spellcheck.s`
- Purpose: negative UX test for mnemonic spell-check suggestions.
- Important symbols/config: malformed mnemonics exercise no-suggestion, single-suggestion, and multi-suggestion cases; strict whitespace checks caret placement and exact wording.
- Dependencies: assembler mnemonic parser and edit-distance spell checker.
- Integration role: protects user-facing diagnostic quality for invalid instruction names.
- Risks/study notes: sensitive to instruction-table growth because new nearby mnemonics could legitimately change suggestion lists.
