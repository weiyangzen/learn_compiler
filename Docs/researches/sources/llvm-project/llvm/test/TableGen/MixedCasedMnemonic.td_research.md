# Research: sources/llvm-project/llvm/test/TableGen/MixedCasedMnemonic.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MixedCasedMnemonic.td`
Purpose: tests case-insensitive asm matching while preserving original-case printing. Important symbols are `AlphabeticallySecondInst` (`BInst`), `AlphabeticallyFirstInst` (`aInst`), and mnemonic aliases; dependency is asm matcher/writer generation. Integration role: verifies matcher tables lowercase and sort mnemonics case-insensitively, while writer strings preserve authored case and alias lowering is canonicalized. Risk/study note: subtle parser/writer consistency check.
