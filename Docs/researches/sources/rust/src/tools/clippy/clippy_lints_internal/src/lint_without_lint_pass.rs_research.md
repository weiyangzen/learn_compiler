# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/lint_without_lint_pass.rs

## Purpose
This late pass enforces internal Clippy lint hygiene: declared lint statics must be associated with a lint pass, must not keep the default generated description, and must carry a valid `clippy::version` attribute.

## Important APIs/Data Structures
`LintWithoutLintPass` stores `declared_lints: FxIndexMap<Symbol, Span>` and `registered_lints: FxIndexSet<Symbol>`. It declares four lints: `LINT_WITHOUT_LINT_PASS`, `DEFAULT_LINT`, `INVALID_CLIPPY_VERSION_ATTRIBUTE`, and `MISSING_CLIPPY_VERSION_ATTRIBUTE`. `LintCollector` is a HIR visitor that records single-segment lint names in generated `lint_vec` bodies.

## Control Flow
`check_item` identifies immutable statics of type `&Lint`, validates the Clippy version attribute, extracts the `desc` field, and records lint names. It also recognizes `impl_lint_pass!` and `declare_lint_pass!` macro output, then visits the generated `lint_vec` body to collect registered lints. `check_crate_post` compares declared and registered sets and emits diagnostics for missing registrations.

## Dependencies
The pass uses `internal_paths::LINT`, `root_macro_call_first_node`, HIR item/type APIs, rustc attribute parsing, and Clippy diagnostic helpers.

## Integration Points
It is registered as a late pass from `lib.rs`. Other internal lint files depend on this pass indirectly because it enforces their registration and version metadata.

## Risks
The pass only understands lints registered through `declare_lint_pass!` and `impl_lint_pass!`, so alternate registration patterns could be false positives. It also assumes lint static initializers contain a `desc` field.

## Test/Build Signals
Tests should cover forgotten lint registrations, default descriptions, invalid semantic versions, missing versions, and macro-expanded span handling for `declare_tool_lint!`.
