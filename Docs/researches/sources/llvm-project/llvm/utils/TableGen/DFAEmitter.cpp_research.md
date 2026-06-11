# Research: sources/llvm-project/llvm/utils/TableGen/DFAEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DFAEmitter.cpp`
- Purpose: implements generic NFA-to-DFA construction plus a TableGen backend for `GenericAutomaton` records. It emits compact C++ transition tables and enough NFA-transition metadata to reconstruct candidate NFA paths from DFA runs.
- Core DFA logic:
  - `DfaEmitter::addTransition` accumulates NFA transitions keyed by `(FromState, Action)`.
  - `constructDfa` performs subset construction starting from NFA state `0`; DFA state IDs come from `UniqueVector`, so the initial DFA state is `1`.
  - `visitDfaState` computes the union of reachable NFA states for each action, sorts/uniques both destination state sets and per-edge `DfaTransitionInfo`, then interns the new DFA state.
- Emission details:
  - `emit` writes `TransitionInfo` as a deduplicated `SequenceToOffsetTable` of zero-terminated `NfaStatePair` sequences, then emits a `NameTransition` struct array ordered by `{FromDfaState, Action}`.
  - `printActionType`/`printActionValue` are virtual hooks; the default action ABI is `uint64_t`.
- Automaton backend:
  - `AutomatonEmitter::run` walks `GenericAutomaton` defs and guards output with `GET_<Name>_DECL`.
  - `Automaton` collects `TransitionClass`, `SymbolFields`, and discovers reachable NFA states by applying `Transition::canTransitionFrom` / `transitionFrom`.
  - `Transition` interprets TableGen symbol fields as `Record*`, `unsigned`, or `std::string`, with per-field type override via `TypeOf_<field>`.
  - `CustomDfaEmitter` prints actions as either a scalar or tuple literal, matching the generated `NameAction` type alias.
- Dependencies/integration: depends on TableGen record APIs, `SequenceToOffsetTable`, `UniqueVector`, and debug tracing. Output is intended for `include/llvm/Support/Automaton.h` consumers.
- Risks:
  - The automaton-state model is bitset-style (`State | NewState` and `(State & NewState) == 0`), so semantic correctness depends on TableGen states being independent bit flags.
  - `Transitions.back().getTypes()` assumes at least one transition record exists.
  - String actions are emitted as quoted literals with no visible escaping logic here.
- Study notes: track the two layers separately: generic subset construction (`DfaEmitter`) and TableGen-specific automaton extraction (`Automaton`/`Transition`).
