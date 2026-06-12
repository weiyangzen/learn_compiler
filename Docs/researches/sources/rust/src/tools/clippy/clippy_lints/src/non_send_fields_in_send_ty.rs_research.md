# Research: sources/rust/src/tools/clippy/clippy_lints/src/non_send_fields_in_send_ty.rs

## Purpose
Warns on positive `Send` impls for ADTs whose fields include types that are not safely sendable, such as `Rc` or unconstrained generic parameters.

## Important APIs/data structures
`NonSendFieldInSendTy` stores whether the raw-pointer heuristic is enabled. `NonSendField` records a field definition, field type, and generic type parameters found inside that type.

## Control flow
`check_item` identifies non-macro positive impls of diagnostic item `Send`, extracts the self ADT and impl args, and scans every variant field. Fields allowed by the selected heuristic are skipped; others produce notes and tailored help for concrete types, bare type parameters, or nested generic parameters.

## Dependencies
Uses rustc trait impl metadata, ADT field types, `ImplPolarity`, Clippy config, `implements_trait`, `is_copy`, lint allow checks, type walking, and diagnostic symbols for `Send` and `NonNull`.

## Integration points
Runs late on impl items rather than field definitions so each generic `Send` impl can be analyzed in its instantiated context.

## Risks
The raw pointer heuristic is intentionally approximate and can miss or allow questionable cases. The lint cannot prove soundness; it surfaces likely hazards in unsafe `Send` impls.

## Test/build signals
Tests should cover concrete `!Send` fields, generic parameters, nested generics, tuples/arrays/slices, raw pointers, `NonNull`, copied scalar fields, negative impls, lint allows on fields, and config toggles.
