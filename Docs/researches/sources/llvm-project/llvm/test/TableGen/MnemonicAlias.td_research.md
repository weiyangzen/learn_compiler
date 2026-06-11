# Research: sources/llvm-project/llvm/test/TableGen/MnemonicAlias.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MnemonicAlias.td`
Purpose: ensures mnemonic alias lowering is emitted once even when multiple instructions with different predicates share the same mnemonic. Important symbols are `AsmCond1/2`, `Subtarget1/2`, multiclass `DefInstruction`, and generated `MnemonicAlias`; dependency is asm matcher generation. Integration role: checks `applyMnemonicAliases` rewrites `foo_alias` to `foo` without embedding predicate logic. Risk/study note: alias canonicalization is intentionally independent of per-instruction predicates.
