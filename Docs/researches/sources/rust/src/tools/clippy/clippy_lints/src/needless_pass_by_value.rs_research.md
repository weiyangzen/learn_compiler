# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_pass_by_value.rs

## Purpose
Finds non-`Copy` function parameters passed by value but not consumed in the function body, and suggests borrowing instead.

## Important APIs/data structures
`NEEDLESS_PASS_BY_VALUE` is implemented by a late lint. `MovedVariablesCtxt` implements `expr_use_visitor::Delegate` and records locals that are consumed. Helpers include `requires_exact_signature`, `get_spans`, and `extract_clone_suggestions` for targeted `Vec` and `String` rewrites.

## Control flow
`check_fn` skips macro expansions, closures, non-Rust ABI or proc-macro-signature functions, and trait impls. It elaborates caller bounds, gathers moved parameters, then examines each argument for name, self, `Copy`, sizedness, allowed traits, `Borrow`, and whether `&T` satisfies the same bounds. Candidates receive either a general `&` suggestion or specialized `Vec -> &[T]` and `String -> &str` suggestions with call-site changes.

## Dependencies
Uses HIR function metadata, typeck signatures, trait selection, lang items, `implements_trait`, `is_copy`, `type_allowed_to_implement_copy`, and expression visitors.

## Integration points
Runs during late function checks and relies on type information plus trait predicates from the current parameter environment. It is closely related to API-shape lints and exact-signature exclusions.

## Risks
Taking a reference is not always the best API design, and trait bounds can make borrowing inappropriate. Destructuring, capacity-sensitive `Vec` methods, and clone/as_str rewrites require conservative handling.

## Test/build signals
Tests should cover moved versus borrowed parameters, generic trait bounds, `Borrow`, function traits, `Vec`/`String` suggestions, proc macros, trait impls, and exact-signature attributes.
