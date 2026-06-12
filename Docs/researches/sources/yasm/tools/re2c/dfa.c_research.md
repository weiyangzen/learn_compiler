# Research: sources/yasm/tools/re2c/dfa.c

## Purpose
`dfa.c` converts compiled regex instructions into DFA states and provides debug/display helpers for characters, spans, states, and whole DFAs.

## Important APIs/Data Structures
- `prtCh()` and `printSpan()` format characters/ranges using the active translation table.
- `State_new()`/`State_delete()` manage `State` allocation.
- `DFA_new()` performs subset construction from `Ins` kernels into `State` records with `Go` spans.
- `DFA_findState()` canonicalizes kernels and reuses existing states.
- `DFA_out()` and `State_out()` dump state transitions for diagnostics.

## Control Flow
`DFA_new()` starts from the closure of the first instruction, processes the todo list, gathers character transitions and terminal rules, closes each transition target into a canonical state, compresses runs into spans, and initializes each state with a match action.

## Dependencies
It depends on `globals.h` for output translation, `substr.h`, `dfa.h`, `ins.h`, and regex structures reachable through `dfa.h`.

## Integration Points
`actions.c` calls `DFA_new()` after compiling regex instructions. `code.c` later augments these states with accept/rule actions and emits code. Debug output from `DFA_out()` is controlled indirectly by the generator pipeline.

## Risks
Subset construction uses instruction mark bits and must always unmark kernels correctly; stale marks can merge or drop states. The `goTo` array is indexed by character ranges and by representative classes, so range bounds and `rep` mapping must remain consistent.

## Test/Build Signals
Generated scanners should behave deterministically for overlapping regexes, priority rules, and character-class equivalence cases. Debug dumps should show stable accept priorities with lower `accept` numbers winning.
