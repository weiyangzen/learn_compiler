# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-numerical-tags.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-numerical-tags.s`
Purpose: verifies that numeric tag IDs are accepted alongside known symbolic tags in public subsections. Key symbols are numeric tags `0..5` in both `aeabi_pauthabi` and `aeabi_feature_and_bits`; risk is accidental restriction to only named tags or incorrect comment/name round-tripping for known numeric IDs.
