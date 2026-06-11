# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/LookupAndRecordAddrsTest.cpp

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/LookupAndRecordAddrsTest.cpp`
- Purpose: verifies async and blocking overloads of `lookupAndRecordAddrs`.
- Important symbols: `Foo`, `Bar`, `FooSym`, `BarSym` from `CoreAPIsBasedStandardTest`; promises used to await async completion; weak-reference mode via `SymbolLookupFlags::WeaklyReferencedSymbol`.
- Dependencies: `AbsoluteSymbols`, `LookupAndRecordAddrs`, `OrcTestCommon`.
- Integration role: checks that successful lookup writes returned addresses into provided `ExecutorAddr*`, failure propagates an error, and weak missing symbols record null `ExecutorAddr()`.
- Risks: only tests address recording, not dispatch ordering or cross-JITDylib search complexity.
- Study notes: weak semantics are the main behavioral distinction; both async and blocking paths are expected to behave identically on results.
