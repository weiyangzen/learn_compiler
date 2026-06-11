# Research: sources/llvm-project/llvm/unittests/TableGen/AutomataTest.cpp

Source group: `group-007263-7a76afcf60eb`
Grouped report: `Docs/researches/groups/group-007263-7a76afcf60eb_research.md`

## `sources/llvm-project/llvm/unittests/TableGen/AutomataTest.cpp`
- Purpose and integration: runtime tests for automata generated from `Automata.td`, confirming that TableGen-emitted transition tables behave correctly through `llvm::Automaton`.
- Important symbols and dependencies: imports generated declarations via `GET_*_DECL` macros and `AutomataTables.inc`/`AutomataAutomata.inc`; tests cover simple DFA acceptance, tuple actions, NFA behavior, bin-packing acceptance, and `getNfaPaths()` explanation output using `gmock` matchers.
- Risks and study notes: correctness depends on generated table layout matching runtime `Automaton<T>` expectations; the `BINS` macro documents the six-bit state encoding used in path assertions, which is the key bridge back to the `.td` model.
