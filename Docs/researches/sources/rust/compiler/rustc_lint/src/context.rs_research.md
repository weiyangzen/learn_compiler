# Research: sources/rust/compiler/rustc_lint/src/context.rs

## Purpose

`context.rs` defines the shared infrastructure used to register lints, resolve lint names and groups, and emit diagnostics from early and late lint passes. It is the central support layer behind the concrete lint implementations in `rustc_lint`.

## Important APIs/Data Structures

`LintStore` owns registered lint definitions, early and late pass factories, name lookup data, and group metadata. `TargetLint` records direct, renamed, removed, and ignored lint names. `LintGroup`, `LintAlias`, and `CheckLintNameResult` model group expansion and user-facing name lookup outcomes. `LateContext` carries `TyCtxt`, body/typeck cache, parameter environment, effective visibilities, lint attribute location, generics, and module scoping. `EarlyContext` wraps `LintLevelsBuilder` and buffered early lints. The `LintContext` trait abstracts lint emission and level lookup across early and late contexts.

## Control Flow

Registration flows through `register_lints`, `register_group`, `register_group_alias`, `register_renamed`, `register_removed`, and pass registration methods. Name checking first accounts for tool scopes, registered tools, rustc/rustdoc exceptions, direct lint names, groups, renamed or removed lints, and Clippy compatibility lookup before returning a `CheckLintNameResult`. Emission flows through `LintContext::opt_span_lint`, which delegates to `tcx.emit_node_span_lint` for late lints and to `LintLevelsBuilder` for early lints.

## Dependencies

The file depends on `rustc_session` lint definitions, `rustc_middle` lint and type APIs, HIR identifiers and nodes, privacy effective visibility, feature information, diagnostics, data layout traits, and edit-distance suggestions from `rustc_span`.

## Integration Points

`LintStore` implements `DynLintStore`, exposing lint groups to session-level consumers. Early and late pass runners construct `EarlyContext` and `LateContext` and then call the common `LintContext` API. Concrete lint passes use `LateContext` helpers such as `typeck_results`, `qpath_res`, `get_def_path`, `get_associated_type`, `precedence`, `expr_or_init`, and layout trait implementations.

## Risks

Name resolution behavior affects command-line lint flags, attributes, tool lints, deprecated names, and suggestions. Mistakes can produce duplicate warnings, suppress real lints, or break external tools. `LateContext::typeck_results` intentionally ICEs outside bodies, so callers must use `maybe_typeck_results` or `qpath_res` when inspecting type paths outside expression bodies.

## Test/Build Signals

Important signals include UI tests for unknown, renamed, removed, grouped, and tool-scoped lints; tests for lint levels and expectations; and compiler builds that instantiate all registered passes. Query and layout helper changes should be checked with late-lint UI suites because many passes rely on this file indirectly.
