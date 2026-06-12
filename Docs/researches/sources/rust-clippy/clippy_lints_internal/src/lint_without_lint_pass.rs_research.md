# Research: sources/rust-clippy/clippy_lints_internal/src/lint_without_lint_pass.rs

## Purpose

This internal lint module enforces quality checks for lint declarations: every declared lint should be registered in a lint pass, descriptions should not remain at the generated default, and Clippy lint statics must have valid `#[clippy::version]` attributes.

## Important APIs/Data Structures

It declares four lints: `LINT_WITHOUT_LINT_PASS`, `DEFAULT_LINT`, `INVALID_CLIPPY_VERSION_ATTRIBUTE`, and `MISSING_CLIPPY_VERSION_ATTRIBUTE`. `LintWithoutLintPass` stores `declared_lints` as an `FxIndexMap<Symbol, Span>` and `registered_lints` as an `FxIndexSet<Symbol>`. `is_lint_ref_type` recognizes `&'static Lint` statics, and `extract_clippy_version_value` reads unparsed tool attributes.

## Control Flow

During `check_item`, immutable statics with type `&Lint` are inspected for description and version metadata, then stored as declared lints. Items expanded from `impl_lint_pass` or `declare_lint_pass` are recognized through `root_macro_call_first_node`; their generated `lint_vec` bodies are traversed by `LintCollector` to collect referenced lint symbols. In `check_crate_post`, every declared lint missing from `registered_lints` emits a warning at the macro call site.

## Dependencies

The module uses local `internal_paths::LINT`, Clippy diagnostics helpers, macro utilities, `is_lint_allowed`, `sym`, rustc HIR visitors, `rustc_attr_parsing::parse_version`, and rustc data structures.

## Integration Points

`lib.rs` registers this stateful late pass and its four lints. It integrates with rustc macro expansion output from `declare_tool_lint!`, `declare_lint_pass!`, and `impl_lint_pass!`.

## Risks

It only recognizes lint-pass registration through the two known macros, so custom implementations can be false positives. It expects a `desc` field in lint statics and a `lint_vec` method in generated impls. Macro span recovery is delicate because declared lint spans can point at generated rustc macro files.

## Test/Build Signals

Expected tests include missing pass registration, default descriptions, malformed versions, missing versions, and valid `"pre 1.29.0"` or semver values. A crate build also validates assumptions about generated macro HIR.
