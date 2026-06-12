# Research: sources/valgrind/callgrind/callstack.c

## Purpose
This module implements Callgrind's synthetic per-thread call stack and uses it to attribute inclusive costs to call arcs.

## Important APIs/Data Structures
It owns `call_stack CLG_(current_call_stack)`. Public APIs are `CLG_(init_call_stack)`, `CLG_(get_call_entry)`, `CLG_(copy_current_call_stack)`, `CLG_(set_current_call_stack)`, `CLG_(push_call_stack)`, `CLG_(pop_call_stack)`, and `CLG_(unwind_call_stack)`.

## Control Flow
The stack starts with a fixed allocation and grows as needed. Pushing a call stores context, stack pointer, return address, optional skipped-function state, entry cost, and JCC. Popping restores context, updates active recursion depth, adds cost differences to the JCC, and triggers function-leave actions. Unwinding pops frames until the saved stack pointer is consistent with the current machine stack.

## Dependencies
It includes `global.h` and calls JCC lookup, context push/restore, cost arithmetic, function active-count lookup, dump/zero operations, signal handler unwinding, and Valgrind stack-pointer access indirectly through callers.

## Integration Points
`bbcc.c` calls this module while interpreting inter-BB control flow. `clo.c` function options such as dump-before, zero-before, dump-after, toggle-collect, and skip-direct-recursion affect push/pop behavior.

## Risks
Stack-pointer heuristics vary by architecture and calling convention. Skipped functions and signal handlers complicate stack state. Incorrect cost snapshots would double-count or lose inclusive costs.

## Test/Build Signals
Callgrind output with correct call counts and inclusive costs, plus tests involving recursion, jumps, skipped functions, and signals, validate this module.
