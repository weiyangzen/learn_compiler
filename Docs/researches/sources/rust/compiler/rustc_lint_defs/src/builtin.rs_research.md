# Research: sources/rust/compiler/rustc_lint_defs/src/builtin.rs

## Purpose

`builtin.rs` declares the compiler's built-in lint statics and the hardwired lint pass that registers lints emitted directly by compiler subsystems. It is definition-heavy rather than algorithmic: the file is the catalog of lint names, default levels, documentation, future-incompatibility metadata, edition migration metadata, feature gates, and special behavior flags.

## Important APIs and Data Structures

- `HardwiredLints` is declared with `declare_lint_pass!` and lists the built-in lints used by the compiler outside a normal lint pass implementation.
- Each `declare_lint!` block expands to a `pub static` `&'static Lint` whose fields are supplied by `rustc_lint_defs::declare_lint`.
- Important lint metadata includes default `Level`, human-readable `desc`, `FutureIncompatibleInfo`, `crate_level_only`, `report_in_external_macro`, `eval_always`, `ignore_deny_warnings`, `feature_gate`, and edition-specific defaults.
- The file also declares `UnusedDocComment`, a small lint pass for `UNUSED_DOC_COMMENTS`, because that lint is associated with a concrete pass separate from the main hardwired registry.
- The declarations cover common warning groups and diagnostics such as `WARNINGS`, `UNUSED_IMPORTS`, `DEAD_CODE`, `UNKNOWN_LINTS`, `UNFULFILLED_LINT_EXPECTATIONS`, edition migration lints, future-incompatible lints, target/ABI lints, doc/attribute lints, linker-message lints, and feature-gated experimental lints.

## Control Flow

There is no runtime control flow in the ordinary sense. Compilation expands the lint declaration macros into static `Lint` values and `LintPass` implementations. At runtime, the lint store can ask `HardwiredLints::get_lints()` for the registered lint statics and downstream compiler code emits diagnostics by referring to these statics.

The effective flow for one declaration is: documentation plus macro arguments enter `declare_lint!`, the macro constructs a `Lint` with defaults from `Lint::default_fields_for_macro()`, optional metadata overrides are applied, then registration code elsewhere consumes the resulting static.

## Dependencies

- Imports `declare_lint`, `declare_lint_pass`, and `fcw` from `rustc_lint_defs`.
- Relies on `Lint`, `Level`, `FutureIncompatibleInfo`, `FutureIncompatibilityReason`, and edition metadata from `lib.rs`.
- Depends on rustc's lint registration machinery outside this file to call the generated `LintPass` APIs and to register removed/renamed lints.
- Documentation comments depend on lint-doc tooling that replaces `{{produces}}` and validates examples.

## Integration Points

- `rustc_lint/src/lib.rs` registers built-in lints and must be updated when lints are removed.
- Compiler passes in name resolution, type checking, borrow checking, const eval, parsing, macro expansion, codegen, linking, and edition migration refer to these lint statics when emitting diagnostics.
- The rustc book and lint documentation pipeline extract these doc comments into user-facing lint documentation.
- Cargo and rustc command-line handling integrate through lint names, default levels, future-incompatibility reporting, and `ignore_deny_warnings` behavior.

## Risks

- Lint names are part of user-facing compiler configuration; renaming or removing a lint requires coordinated compatibility handling.
- Default-level changes can break crates, especially changes to `Deny`, `Forbid`, future-incompatible lints, and edition migration lints.
- `HardwiredLints` has tidy alphabetical markers; ordering mistakes can trip tidy checks.
- Documentation examples are executable or checked by lint-doc tooling, so stale examples can fail validation.
- Metadata mismatches are subtle: a lint that should be `crate_level_only`, feature-gated, future-incompatible, or ignored by `-D warnings` can produce incorrect diagnostics or migration behavior.

## Test and Build Signals

- Successful compilation of `rustc_lint_defs` confirms the macro declarations expand and all referenced metadata symbols exist.
- `./x.py test src/tools/lint-docs` validates lint documentation style and example output.
- Tidy checks validate alphabetical regions and documentation conventions.
- Compiler UI tests for individual lints are the behavioral signal that each declaration's name, level, future-compatibility status, and documentation examples remain aligned with diagnostics.
