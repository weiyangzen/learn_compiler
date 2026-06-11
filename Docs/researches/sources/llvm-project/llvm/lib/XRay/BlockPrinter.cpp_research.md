# Research: sources/llvm-project/llvm/lib/XRay/BlockPrinter.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/BlockPrinter.cpp`
- Purpose: pretty-prints FDR blocks with block/preamble/body/metadata formatting on top of `RecordPrinter`.
- Key symbols/config: `CurrentState` controls layout; each `visit(...)` emits separators like `[New Block]`, `Preamble:`, `Body:`, `Metadata:`, `*`, `-`, and `***`.
- Dependencies/integration: wraps another printer/visitor (`RP`) and is intended for human-readable inspection of indexed FDR blocks.
- Risks/study notes: formatting is stateful rather than structural, so odd record orderings can yield awkward output even if records are still printable.
