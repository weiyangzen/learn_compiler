# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rb.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rb.s`
Purpose: positive encode/decode tests for `ld1rb` replicating into `.b/.h/.s/.d` vectors from scalar memory with optional immediate byte offset. Important symbols: destination-width-specific encodings and max offset `#63`. Integration role: regression guard for replicated byte loads and their sign/zero-extension destination patterns. Risks/study notes: printer always canonicalizes to vector-list form.
