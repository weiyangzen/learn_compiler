# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-aeabi-known.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-aeabi-known.s`
Purpose: checks assembly printing and ELF serialization of known public AEABI build-attribute subsections. Important configuration is `.aeabi_subsection aeabi_pauthabi|aeabi_feature_and_bits` with named and numeric tags (`Tag_PAuth_*`, `Tag_Feature_*`); integration is the `.ARM.attributes` writer/reader path, and the study point is duplicate tags and exact ULEB128 hex layout.
