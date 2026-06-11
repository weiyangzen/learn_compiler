# Research: sources/llvm-project/llvm/tools/llvm-profgen/PerfReader.h

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/PerfReader.h`
Purpose: declares perf/ETM readers, trace/intermediate data structures, context keys, sample counters, and the virtual unwinding state machine.

Important symbols/configuration:
- Input/model enums and structs: `InputFormat`, `PerfContent`, `InputFile`, `LBREntry`, `PerfSample`.
- Generic hashed wrapper: `Hashable<T>` used for `PerfSample` and `ContextKey`.
- Range/branch/data-access counters: `SampleCounter`, `ContextSampleCounterMap`.
- Context identifiers:
  - `ContextKey` base with LLVM-style RTTI.
  - `StringBasedCtxKey` for symbolized contexts.
  - `AddrBasedCtxKey` for unsymbolized/pseudo-probe contexts.
- `UnwindState` and nested `ProfiledFrame` encode the unwinder’s mutable call-stack trie and current LBR/IP position.
- Reader classes:
  - `PerfReaderBase`
  - `PerfScriptReader`
  - `LBRPerfReader`
  - `HybridPerfReader`
  - `UnsymbolizedProfileReader`
  - `ETMReader`
- Utility stacks: `FrameStack`, `AddressStack`.

Dependencies:
- Includes `ProfiledBinary.h`, command-line/error support, regex, streams/maps, LLVM casting.

Integration role:
- Defines the data model shared across perf parsing, unwinding, unsymbolized profile serialization, and later profile generation.

Risks:
- Hash/equality are hand-rolled; correctness depends on stable `getHashCode`/`isEqual` implementations.
- `PerfSample` aggregation stores whole call/LBR stacks; memory use can grow with trace diversity.
- `UnwindState` mutates a trie of `ProfiledFrame`s during replay; subtle invariants matter, especially `CurrentLeafFrame`/`InstPtr` alignment.
- Several comments acknowledge heuristic behavior around bogus ranges, external frames, and inlining.

Study notes:
- Read this header before `PerfReader.cpp`; it provides the conceptual model for all parsing and unwinding logic.
- `isValidFallThroughRange` is a small but central invariant used throughout range handling.
