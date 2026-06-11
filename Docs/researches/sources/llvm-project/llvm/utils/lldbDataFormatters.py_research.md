# Research: sources/llvm-project/llvm/utils/lldbDataFormatters.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/lldbDataFormatters.py`
- Purpose: LLDB Python formatters/synthetic children providers for common LLVM types.
- Important symbols/config: `__lldb_init_module` registers summaries/providers for `SmallVector`, `ArrayRef`, `SmallString`, `StringRef`, `ConstString`, `PointerIntPair`, `PointerUnion`, `DenseMap`, `DenseSet`, `Expected`, and `SmallBitVector`.
- Dependencies: `lldb` Python API, `collections`, `typing`; deep reliance on LLVM C++ layout details and template argument ordering.
- Integration role: improves debugger inspection of LLVM data structures without recompilation or custom C++ plugins.
- Risks: layout-coupled code can silently rot as LLVM internals change; several heuristics are explicitly imperfect, notably `DenseMapSynthetic` with tombstones and `PointerUnion` tag recovery; weak error handling often returns partial/empty synthetic state.
- Study notes: `StringRefSummaryProvider` caps reads using LLDB’s `target.max-string-summary-length`; `ExpectedSynthetic` handles `reference_wrapper` specially; `DenseMapSummary` warns on a single tombstone because the uniqueness heuristic cannot disambiguate it.
