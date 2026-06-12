# Research: sources/rust-clippy/clippy_lints/src/non_send_fields_in_send_ty.rs

## Purpose
Warns about positive `unsafe impl Send` blocks for ADTs containing fields that appear unsafe to send across threads.

## Important APIs/Data Structures
`NonSendFieldInSendTy` stores whether the raw-pointer heuristic is enabled. `NonSendField` records a field definition, field type, and generic parameters. Helpers classify allowed field types and collect type parameters.

## Control Flow
`check_item` starts from positive impls of diagnostic item `Send`, resolves the self ADT and impl arguments, then checks every variant field. A field is allowed if it implements `Send`, is acceptable under the chosen raw-pointer heuristic, or is copy without pointer-like internals when the heuristic is disabled. Diagnostics note each offending field and suggest thread-safe types or generic `Send` bounds.

## Dependencies
Uses Clippy config, HIR impl/field nodes, rustc trait implementation queries, type walking, lint allowance checks, and diagnostic item `Send`/`NonNull`.

## Integration Points
Analyzes impls rather than field definitions so generic substitutions for the actual `Send` impl are available.

## Risks
The raw-pointer heuristic is explicitly imperfect. Some `!Send` marker types are intentional, while some nested generic cases may need more precise bounds.

## Test/Build Signals
Tests should cover generic fields, `Rc`, raw pointers, `NonNull`, arrays/tuples/ADTs, lint allows on fields, negative impls, macro expansions, and heuristic config changes.
