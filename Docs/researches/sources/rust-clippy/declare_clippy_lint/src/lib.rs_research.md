# Research: sources/rust-clippy/declare_clippy_lint/src/lib.rs

## Purpose
Small support crate for declaring Clippy lints and registering them into rustc lint groups with Clippy-specific metadata.

## Important APIs/Data Structures
Exports `LintListBuilder`, `LintCategory`, `LintInfo`, `declare_clippy_lint_inner!`, and `declare_clippy_lint!`. `LintListBuilder` stores per-category `LintId` vectors plus raw lint references. `LintInfo` records the rustc lint, category, documentation-derived explanation, source location, and version.

## Control Flow
Lint declarations expand through category-specific macro arms, choose default lint levels by category, call `declare_tool_lint!`, and emit a static `*_INFO` record. Registration inserts raw lints and then registers Clippy groups such as `clippy::all`, `clippy::cargo`, `clippy::pedantic`, and `clippy::restriction`.

## Dependencies
Depends on `rustc_lint` and re-exports `rustc_session` for macro expansion. It uses unstable macro metavariable concatenation and rustc private APIs.

## Integration Points
Consumed by Clippy lint crates and the driver registration path. The generated `LintInfo` records feed declared-lint lists, documentation generation, test metadata checks, and lint group construction.

## Risks
Category-to-level mappings are policy-sensitive: correctness lints are denied by default, core groups contribute to `clippy::all`, and cargo/nursery/pedantic/restriction are excluded from `all`. Macro changes can break many lint declarations at compile time.

## Test/Build Signals
Build validation is the primary signal because macros expand across all lint declarations. Metadata tests and driver registration exercise group consistency and generated `LintInfo` fields.
