# Research: sources/llvm-project/llvm/unittests/DebugInfo/PDB/PublicsStreamTest.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/PublicsStreamTest.cpp`
- **Purpose:** Tests `PublicsStream::findByAddress` and related address-map behavior using a synthetic publics stream built in memory.
- **Important symbols/configuration:** `PublicSym` intentionally stores non-null-terminated names to catch accidental C-string misuse; `MockPublics` builds MSF/GSI/public and symbol streams; `GSymbols` encodes duplicate-address cases; `nthSymbolAddress` introspects the underlying record order.
- **Dependencies:** Uses PDB native stream builders (`GSIStreamBuilder`, `PDBFileBuilder`-adjacent pieces), MSF layout/stream classes, CodeView symbol deserialization, and `PublicsStream`/`SymbolStream`.
- **Integration role:** Covers a real integration slice from symbol emission into GSI/publics layout, then lookup by `(segment, offset)` and decoding back into `PublicSym32`.
- **Risks:** Assumes ordering semantics for duplicate addresses; changes in builder sort/order rules could legitimately alter expectations. The corruption test mutates backing bytes directly, so it is tightly coupled to record layout details.
- **Study notes:** Strong reference for how public symbol tables, address maps, and record streams fit together in LLVM’s native PDB reader/writer stack.
