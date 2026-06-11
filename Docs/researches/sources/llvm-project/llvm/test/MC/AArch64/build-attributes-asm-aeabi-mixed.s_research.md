# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-mixed.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-mixed.s`
Purpose: exercises mixed public and private build-attribute subsections, mixed types, and subsection revisiting. Key items are custom subsections, NTBS vs ULEB128 payloads, and repeated writes to `aeabi_pauthabi`/`aeabi_feature_and_bits`; integration is subsection table merging and serialization order, with risk around cross-subsection state retention and duplicate-tag overwrite behavior.
