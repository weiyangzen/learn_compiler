# Research: sources/valgrind/callgrind/context.c

## Purpose
This module manages function-context stacks and interns `Context` objects representing call-chain-sensitive execution contexts.

## Important APIs/Data Structures
It owns `fn_stack CLG_(current_fn_stack)` and static `cxt_hash cxts`. Public APIs include `CLG_(init_fn_stack)`, `CLG_(copy_current_fn_stack)`, `CLG_(set_current_fn_stack)`, `CLG_(init_cxt_table)`, `CLG_(get_cxt)`, and `CLG_(push_cxt)`.

## Control Flow
Function stacks are initialized and copied on thread switches. `CLG_(push_cxt)` stores the previous context in the current call-stack entry, optionally avoids pushing equivalent grouped functions, resizes the function stack if needed, updates active counts for first functions, and interns or reuses a `Context` based on the top function and configured caller separation.

## Dependencies
It depends on `global.h`, `CLG_(get_fn_entry)`, current execution state, current call stack, and command-line separation settings stored in function nodes.

## Integration Points
Call stack pushes must call `CLG_(push_cxt)` before creating non-skipped call entries. BBCC lookup uses the current context to pick a cost center. Dump compression uses context `base_number` values.

## Risks
Context identity uses function-node pointer chains and configurable sizes; wrong stack restoration corrupts attribution. Function groups can intentionally suppress context changes, so matching semantics must stay aligned with `clo.c`.

## Test/Build Signals
Correct `--separate-callers`, grouped function, and recursion-separated output validate context interning and stack behavior.
