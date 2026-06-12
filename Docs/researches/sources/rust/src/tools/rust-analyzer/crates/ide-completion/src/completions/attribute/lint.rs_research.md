# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/lint.rs

## Purpose
This module completes lint names inside lint-level attributes such as `allow`, `warn`, `deny`, `forbid`, and `expect`.

## Important APIs/data structures
- `complete_lint` is the entry point.
- Lint sources are generated `CLIPPY_LINT_GROUPS`, `DEFAULT_LINTS`, `CLIPPY_LINTS`, and `RUSTDOC_LINTS`.
- Each completion carries `Documentation` from generated lint descriptions.

## Control flow
The function chains all known lint sets, splits labels into optional namespace and lint name, filters by whether the completion context is qualified, suppresses existing lint paths with matching qualifier/name pairs, then emits attribute completion items. In unqualified contexts, qualified lints keep their full `qual::name` label; in qualified contexts, only the local name is shown.

## Dependencies
It depends on generated lint metadata, syntax path analysis, and shared completion item/context types.

## Integration points
`attribute.rs` calls this for lint-level known-attribute inputs and passes whether the current path has a colon-qualified prefix.

## Risks
The FIXME notes that `Lint` labels include namespace paths, so split logic is local and must match metadata shape. Existing-lint detection ignores deeper qualifiers, which is probably intentional but can miss malformed or unusual syntax. Generated lint metadata freshness controls correctness.

## Test/build signals
No inline tests are present. Fixture tests should cover default, clippy, rustdoc, qualified completion, documentation, and duplicate suppression.
