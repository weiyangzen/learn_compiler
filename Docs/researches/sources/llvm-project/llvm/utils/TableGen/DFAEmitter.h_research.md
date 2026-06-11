# Research: sources/llvm-project/llvm/utils/TableGen/DFAEmitter.h

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/DFAEmitter.h`
- Purpose: declares the reusable DFA builder used by multiple TableGen backends.
- Important types:
  - `state_type = uint64_t` for NFA states, with initial state fixed at `0`.
  - `action_type = uint64_t` by default.
  - Internal `dfa_state_type = unsigned` indexes `UniqueVector<DfaState>`.
  - `DfaState` is a sorted set-like `SmallVector<state_type, 4>` representing a subset of NFA states.
  - `DfaTransitionInfo` stores `(fromNfaState, toNfaState)` pairs for one DFA edge.
- State/configuration storage:
  - `Actions`, `NfaTransitions`, `NfaStates`, `NumNfaTransitions`.
  - `DfaStates` and `DfaTransitions`, where each deterministic transition holds both target DFA state and its originating NFA transition relation.
- API surface: `addTransition`, `emit`, plus protected formatting hooks `printActionType` and `printActionValue`.
- Integration role: this header is the contract shared by `DFAEmitter.cpp` and consumers like `DFAPacketizerEmitter.cpp`; comments explicitly tie emitted tables to `Support/Automaton.h`.
- Risks/study notes:
  - Comment notes `UniqueVector` reserves ID `0`; generated code must treat DFA state `1` as initial.
  - Transition/action ordering is deterministic because containers are ordered (`std::set`, `std::map`), which matters for stable generated output.
