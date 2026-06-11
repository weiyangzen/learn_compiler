# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-non_aeabi.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-non_aeabi.s`
Purpose: positive coverage for private and custom `aeabi_*` subsections using arbitrary numeric tags and both value types. Key symbols are `private_subsection_*`, `aeabi_2`, `aeabi_3`, numeric tags like `876`, and quoted/unquoted NTBS values; integration is generic `.ARM.attributes` emission beyond public schemas, with risk around string tokenization and subsection merging.
