# Research: sources/rust/compiler/rustc_lint_defs/src/lib.rs

## Purpose

`lib.rs` is the crate root and shared definition layer for rustc lints. It defines the core lint metadata types, lint levels, expectation identifiers, future-incompatibility metadata, formatting helpers, and macros used by other crates and by `builtin.rs` to declare lints and lint passes.

## Important APIs and Data Structures

- `pluralize!` and `listify` are diagnostic text helpers for user-facing messages.
- `Applicability` describes whether a suggestion can be machine-applied, may be incorrect, contains placeholders, or is unspecified.
- `LintExpectationId`, `UnstableLintExpectationId`, and `StableLintExpectationId` connect emitted diagnostics to `#[expect]` attributes. Stable IDs use `HirId`, `attr_index`, and `lint_index`; unstable IDs use `AttrId` before HIR lowering.
- `Level` models lint severity: `Allow`, `Expect`, `Warn`, `ForceWarn`, `Deny`, and `Forbid`.
- `Lint` is the central static specification for one lint, including name, default level, description, edition override, feature gate, future-incompatibility metadata, external-loading state, and special flags.
- `FutureIncompatibleInfo`, `FutureIncompatibilityReason`, `ReleaseFcw`, and `EditionFcw` encode future breakage rationale and references.
- `LintId` identifies a lint by pointer equality while using the lint name for stable hashing and stable comparison.
- `DeprecatedSinceKind` and `RegisteredTools` provide supporting data models for diagnostics/tool lint handling.
- Macros `declare_lint!`, `declare_tool_lint!`, `impl_lint_pass!`, `declare_lint_pass!`, and `fcw!` define the declarative API for lint authors.

## Control Flow

Most behavior is simple conversion and metadata construction. `Level` converts to and from strings or symbols, maps to command-line flags, and exposes `is_error`. `Lint::default_level` selects an edition-specific level when the current edition is at or after the configured edition, otherwise it returns the normal default.

Expectation IDs flow from unstable AST-attached IDs into stable HIR-attached IDs after lowering. Stable hashing requires `lint_index` to be present, preventing incomplete expectation IDs from entering incremental-cache keys.

The declaration macros are the main compile-time control flow: callers provide lint metadata, optional annotations, and flags; the macro fills omitted fields from `default_fields_for_macro()` and emits static `Lint` values or `LintPass` implementations.

## Dependencies

- Uses `rustc_data_structures` for `FxIndexSet` and stable hashing traits.
- Uses `rustc_error_messages` for diagnostic argument conversion.
- Uses `rustc_hir_id::HirId` and `rustc_span::{AttrId, Ident, Symbol, sym}` for compiler identity and symbol data.
- Uses derive macros from `rustc_macros` and serialization from `serde`.
- Re-exports `rustc_span::edition::Edition` and `Level::*`.
- Exposes the `builtin` module declared in `builtin.rs`.

## Integration Points

- Lint declaration files use this crate's macros to create static lint definitions.
- Lint-level parsing, command-line flag reporting, diagnostic rendering, and `#[expect]` fulfillment all depend on these types.
- Incremental compilation depends on stable hashing behavior for `StableLintExpectationId` and `LintId`.
- External tools such as Clippy use `declare_tool_lint!` and externally loaded lint metadata.
- Edition migrations and future-incompatibility reports use `FutureIncompatibilityReason::edition()` and `reference()`.

## Risks

- `LintId` uses pointer equality for runtime identity; duplicating or recreating lint statics can break identity semantics.
- Stable hashing panics if a stable expectation ID lacks `lint_index`, so callers must complete IDs before hashing.
- `Level::from_str` intentionally does not construct `Expect`; callers that forget this can mishandle command-line or attribute parsing.
- Macro defaults are broad and subtle; adding a field to `Lint` requires updating `default_fields_for_macro()` and macro construction paths.
- Future-incompatibility metadata affects cargo reports and edition migrations, so incorrect `report_in_deps` or edition values can create noisy or missing warnings.

## Test and Build Signals

- Building `rustc_lint_defs` checks macro expansion, trait impls, and type compatibility.
- Downstream compiler and lint crates validate that public macros and data structures remain source-compatible.
- Incremental compilation tests and UI tests involving `#[expect]` exercise stable expectation IDs.
- Lint documentation tests and future-incompatibility UI tests validate `fcw!`, references, and diagnostic wording behavior.
