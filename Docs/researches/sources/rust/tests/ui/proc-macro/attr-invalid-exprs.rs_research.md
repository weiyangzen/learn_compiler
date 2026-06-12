# Research: sources/rust/tests/ui/proc-macro/attr-invalid-exprs.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR expected expression, found end of macro arguments`, `ERROR macro expansion ignores `,` and any tokens...`. The file has 29 line(s) and 698 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- crate attributes: `feature(proc_macro_hygiene)`, `feature(stmt_expr_attributes)`
- item attributes: `no_output`, `duplicate`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `attr_stmt_expr`, `attr_stmt_expr::{duplicate, no_output}`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR expected expression, found end of macro arguments`; `ERROR macro expansion ignores `,` and any tokens following`.
