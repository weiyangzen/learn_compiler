# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-only-conditionals.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-only-conditionals.s`
Purpose: checks conditionally executed Thumb instructions that only make sense inside IT blocks, including barriers and coprocessor instructions. Important configuration is `thumbv7-apple-ios`, and key symbols are IT masks (`itte`, `itet`, `itt`) paired with conditional mnemonics like `dmbeq`, `cdpgt`, `mcrrle`. Study note: it verifies that assembler canonicalizes barrier immediates to names like `ish`, `nsh`, and `sy`.
