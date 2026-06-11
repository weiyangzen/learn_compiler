# Research: sources/llvm-project/llvm/utils/TableGen/Common/PredicateExpander.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/PredicateExpander.h`
- Purpose: declares the generic predicate-expansion engine and the STI-specific function emitter.
- Important symbols/configuration: `PredicateExpander` tracks three emission modes: by-ref vs pointer, negated vs normal, and MC vs MachineInstr; it exposes granular `expandCheck*` helpers plus recursive `expandPredicate`/`expandStatement`; `STIPredicateExpander` adds class prefixing and definition/declaration control.
- Dependencies: LLVM `ArrayRef`, `StringRef`, `raw_ostream`, and forward declarations for scheduling predicate structures.
- Integration role: shared interface for TableGen backends that need to expand predicate records into concrete C++.
- Risks: API is stateful; callers that toggle negate/by-ref/MC flags must restore them correctly around nested expansion. Unsupported predicate record classes are not recoverable.
- Study notes: read this as a code-emission DSL wrapper over TableGen predicate records.
