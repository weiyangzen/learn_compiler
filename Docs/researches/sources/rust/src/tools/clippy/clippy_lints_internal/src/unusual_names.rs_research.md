# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/unusual_names.rs

## Purpose
This internal lint enforces conventional variable and parameter names for common rustc/Clippy concepts, improving consistency in Clippy source code.

## Important APIs/Data Structures
The pass is `UnusualNames` for `UNUSUAL_NAMES`. The `USUAL_NAMES` table maps `PathLookup` entries to display type names and accepted symbols, covering `Applicability` (`app` or `applicability`), `EarlyContext` (`cx`), `LateContext` (`cx`), and `TyCtxt` (`tcx`).

## Control Flow
`check_stmt` examines `let` bindings with initializers and checks the binding pattern against the initializer type. `check_fn` skips closures, then zips function parameter patterns with the function signature input types. `check_pat_name_for_ty` peels references, matches the type against the table, ignores `self` and underscore-prefixed names, and emits help with the preferred names.

## Dependencies
The lint depends on `internal_paths::{APPLICABILITY, EARLY_CONTEXT, LATE_CONTEXT, TY_CTXT}`, rustc HIR/type APIs, `itertools::Itertools` for display text, and Clippy diagnostics.

## Integration Points
Registered as a late pass in `lib.rs`. It uses the same `internal_paths` registry as other internal lints.

## Risks
The lint only handles direct binding patterns. Destructuring, aliases, or intentionally short-lived locals may not be covered or may need an allow attribute.

## Test/Build Signals
UI tests should cover variable initializers, function parameters, reference types, ignored `_name` bindings, and accepted names.
