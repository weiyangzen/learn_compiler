# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/on_unimplemented.rs

## Purpose

This file evaluates `#[rustc_on_unimplemented]` metadata for failed positive trait obligations. It constructs the filter options and formatting arguments that trait authors use to customize missing-implementation diagnostics.

## Important APIs/Data Structures

- `TypeErrCtxt::on_unimplemented_note` is the public entry point. It rejects non-positive predicates, builds components, finds the trait's `OnUnimplemented` directive, and evaluates it into a `CustomDiagnostic`.
- `TypeErrCtxt::on_unimplemented_components` returns `FilterOptions` and `FormatArgs`.
- `TypeErrCtxt::describe_enclosure` maps the obligation body to user-facing item context such as function, trait method, method, or closure kind.
- `FilterOptions` is populated with self-type selectors, desugaring cause, direct/derived status, crate-local flag, and generic argument selectors.
- `FormatArgs` contains printable `{This}`, sugared trait path, generic args, and item context.

## Control Flow

`on_unimplemented_note` first checks polarity because custom missing-impl messages are only used for positive obligations. It then delegates to `on_unimplemented_components`, looks up the trait attribute, and evaluates the directive if present.

Component construction records whether the obligation is direct or derived from another obligation, records desugaring and main-function causes, and prints canonical selector strings under `with_no_trimmed_paths` and `with_no_visible_paths`. It adds selectors for the self type, ADT identity type, ADT description, integral types, array and slice shapes, function pointer/function definition categories, dynamic trait object contents, and immutable slices of integral types. It also records generic parameter selectors, including unresolved ADT identity forms for type arguments. User-facing `FormatArgs` are printed separately with short type paths and possible long-type path side-channel storage.

## Dependencies

The file depends on HIR node lookup for item context, `rustc_hir::attrs::diagnostic` command types, attribute lookup through `find_attr!`, trait printing APIs, generic parameter metadata, type shape inspection, and `TypeErrCtxt::short_string` support through `long_ty_path`.

## Integration Points

`fulfillment_errors.rs` calls `on_unimplemented_note` when building E0277 messages for missing trait implementations. `report_host_effect_error` also uses `on_unimplemented_components` to evaluate `#[rustc_on_unimplemented]`-style `OnConst` directives on impls. The resulting `CustomDiagnostic` can replace the primary message, add labels, add notes, or label the parent body.

## Risks

The matching language is string-based, so selector formatting changes can silently affect which custom diagnostics apply. Adding or removing self-type aliases changes diagnostic selection across the compiler. The file intentionally prints canonical paths for filters but shorter user-facing paths for format args; mixing those modes would make diagnostics either fail to match or become too verbose.

## Test/Build Signals

Useful signals are UI tests for `#[rustc_on_unimplemented]` custom messages, labels, notes, generic-arg filters, `Self` filters for arrays/slices/integrals/functions/dyn traits, direct-versus-derived matching, desugaring matching, and const trait custom messages. Build breakage would follow changes in diagnostic attribute structures, HIR node variants, or generic parameter APIs.
