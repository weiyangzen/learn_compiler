# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrTable.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrTable.td`
Defines table operations for reference types: `TABLE_GET`, `TABLE_SET`, `TABLE_GROW`, `TABLE_FILL`, `TABLE_SIZE`, and `TABLE_COPY`, plus custom SDNodes `WebAssemblyTableGet`/`WebAssemblyTableSet`. Important symbols are the `TABLE<rc,suffix>` multiclass and patterns using `WebAssemblyWrapper tglobaladdr:$table` to bind table symbols. It integrates table intrinsics and SelectionDAG nodes into concrete opcodes, gated mostly by `HasReferenceTypes` and additionally `HasExceptionHandling` for `EXNREF`. Risks/study notes: table operands are still `table32_op`, so address-width generalization is limited here, and side-effect modeling relies on `mayLoad`/`mayStore` rather than richer memory abstractions.
