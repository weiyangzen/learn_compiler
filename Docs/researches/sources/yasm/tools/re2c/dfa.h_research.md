# Research: sources/yasm/tools/re2c/dfa.h

## Purpose
`dfa.h` declares the DFA, state, transition, and action model used between regex compilation and C code emission.

## Important APIs/Data Structures
- `ActionType` enumerates emitted scanner actions.
- `Action` stores action-specific metadata, including accept save arrays and rule pointers.
- `Span` and `Go` represent transition ranges and their target states.
- `State` stores label, accepted rule, graph links, kernel instructions, base-state flag, transitions, and action.
- `DFA` stores character bounds and linked state lists.
- Inline constructors such as `Action_new_Match()`, `Action_new_Save()`, and `Action_new_Rule()` attach actions to states.

## Control Flow
This header does not run control flow, but its constructors mutate `State.action` immediately. Consumers create raw DFA states in `dfa.c`, then `code.c` replaces or augments actions during emission.

## Dependencies
It includes `re.h`, which includes token and instruction definitions. It declares functions implemented in `dfa.c` and `code.c`.

## Integration Points
This header is the shared contract between `actions.c`, `dfa.c`, and `code.c`. Option-controlled code generation relies on the `Action_readAhead()` helper and state/action relationships declared here.

## Risks
Several constructors allocate with `malloc()` and do not check for failure. Ownership of arrays inside `Action.Accept` is external and must outlive emission. Inline functions in a header increase duplication and can hide allocation behavior from callers.

## Test/Build Signals
Any compile of `re2c` validates the declarations against implementations. Runtime signals come from generated scanners that exercise all action types: simple match, backtracking accept, save marker, and rule execution.
