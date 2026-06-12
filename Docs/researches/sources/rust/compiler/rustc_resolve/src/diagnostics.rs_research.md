# Research: sources/rust/compiler/rustc_resolve/src/diagnostics.rs

## Purpose

`diagnostics.rs` is the resolver's diagnostic construction layer. It converts resolver state and internal resolution failures into `rustc_errors::Diag` values, lints, suggestions, and notes for name conflicts, unresolved paths, macro lookup failures, privacy violations, ambiguous names, visibility errors, and import-fix hints. The file is explicitly allowed to be long (`// ignore-tidy-filelength`) because it centralizes user-facing resolver recovery and message shaping rather than core resolution mechanics.

## Important APIs and Data Structures

The main implementation block is `impl<'ra, 'tcx> Resolver<'ra, 'tcx>`. Its high-level entry points are `report_errors`, `report_error`, `into_struct_error`, `report_vis_error`, `report_path_resolution_error`, `lookup_import_candidates`, `unresolved_macro_suggestions`, `add_typo_suggestion`, `report_conflict`, `check_for_module_export_macro`, `find_cfg_stripped`, and `struct_ctor`.

The file defines small diagnostic support types:

- `Suggestion = (Vec<(Span, String)>, String, Applicability)` represents multipart edits, message text, and applicability.
- `LabelSuggestion = (Ident, bool)` stores a label candidate and whether it is reachable.
- `StructCtor` stores constructor resolution, constructor visibility, and field visibilities; `has_private_fields` checks whether any field is inaccessible from a module.
- `SuggestionTarget` distinguishes typo matches from a single valid item.
- `TypoSuggestion` stores a suggested symbol, optional definition span, resolution, and target kind.
- `ImportSuggestion` stores candidate import metadata: target `DefId`, description, AST path, accessibility, doc-hidden filtering, whether it came through an import, optional note, and stability.
- `DiagMode` tells candidate rendering whether suggestions are for normal imports, pattern paths, or import diagnostics.

Helper visitors include `UsePlacementFinder`, which finds where a `use` item can be inserted, and `BindingVisitor`, which extracts pattern binding names for typo diagnostics.

## Control Flow

`report_errors` drains delayed diagnostic queues from the resolver. It first rechecks delayed visibility resolution, then reports queued use-injection diagnostics with import suggestions, buffers macro-export absolute-path lints, emits or buffers ambiguity diagnostics depending on whether each ambiguity is a lint or hard error, and finally deduplicates and emits privacy errors by `dedup_span`.

`report_conflict` handles duplicate names. It normalizes ordering so the second binding is reported, computes the namespace-specific error code, creates a `NameDefinedMultipleTime` diagnostic, then decides whether to suggest removing a duplicate import, removing one nested binding, or renaming an import with `as`.

`into_struct_error` maps `ResolutionError` variants to structured diagnostics from `errors.rs`. It also performs context-specific recovery: adding generic-parameter suggestions for inner items, collecting pattern-binding typo/import candidates, detecting unresolved cfg-stripped items, and producing lifetime/label/trait-impl diagnostics. `report_vis_error` is the analogous mapping layer for `VisResolutionError`.

Candidate lookup flows through `add_scope_set_candidates`, `early_lookup_typo_candidate`, `lookup_import_candidates_from_module`, and `lookup_import_candidates`. The module search walks modules and submodules, tracks seen modules, filters inaccessible or doc-hidden external items, handles reexports, avoids imported variants in problematic contexts, records stability, and adds edition-specific prelude notes for traits such as `TryInto`, `TryFrom`, and `FromIterator`.

Macro diagnostics start in `unresolved_macro_suggestions`. It registers macros from all crates for suggestions, searches local scopes for typos, checks whether missing attributes may be derive helper attributes via `detect_derive_attribute`, renders import candidates, handles common macro-specific mistakes such as unnamed `macro_rules!`, unsafe traits in `derive`, macro definitions appearing later, wrong macro kind, missing `#[macro_use]`, and `Default` derive suggestions for enums.

Privacy diagnostics are built by `report_privacy_error`. It emits the private-item diagnostic, optionally suggests default-field-value struct update syntax, searches for public import alternatives, prints the import chain that led to the inaccessible item, annotates private tuple constructor fields and `#[non_exhaustive]` foreign ADTs, and finally proposes a direct or reexported path replacement when the use shape can safely be rewritten.

Path-resolution recovery is handled by `report_path_resolution_error` and `make_path_suggestion`. It tailors messages for crate-root failures, 2015 versus 2018 editions, `Self` in imports, uppercase names that resolved as values instead of types, missing crates, similar module/crate names, existing source files that need `mod ident;`, and missing `self::`, `crate::`, `super::`, or external crate prefixes.

`show_candidates` is the shared renderer for import candidates. It separates accessible from inaccessible candidates, imposes deterministic ordering, prefers local and `std` paths over `core`/foreign alternatives where appropriate, emits either import insertion suggestions or path-in-pattern suggestions, and notes inaccessible candidates separately.

## Dependencies

This file depends heavily on compiler internals: `rustc_ast` for AST nodes, paths, visitors, and pretty-printing; `rustc_errors` for diagnostics, codes, spans, and suggestions; `rustc_hir::def` and `def_id` for namespaces and definition kinds; `rustc_middle::ty::TyCtxt` and `Visibility`; `rustc_session` for lints and session/source-map helpers; `rustc_span` for identifiers, symbols, hygiene, editions, and span manipulation; and resolver-local modules such as `errors`, `imports`, `late`, and resolver data types (`Decl`, `Import`, `Module`, `ParentScope`, `ResolutionError`, `PrivacyError`, `UseError`, and others).

External utility crates include `itertools` for candidate grouping/equality checks, `thin_vec` for AST path segment vectors, `tracing` for debug/instrumentation, and `rustc_data_structures` maps/sets including deterministic unordered collections used in diagnostics.

## Integration Points

`diagnostics.rs` is called by name resolution after or during resolution failures. It consumes resolver queues such as `delayed_vis_resolution_errors`, `use_injections`, `ambiguity_errors`, `privacy_errors`, macro export errors, stripped cfg items, `struct_ctors`, field visibility/default tables, prelude state, macro maps, and module resolution tables.

It integrates with `errors.rs` by constructing the typed diagnostic structs and subdiagnostics declared there. It integrates with import resolution through `Import`, `ImportKind`, module child iteration, glob importer metadata, and `record_use` to suppress secondary unused-import warnings when a better diagnostic already references an import. It also feeds the lint buffer for edition and ambiguity lints instead of always emitting hard errors.

The public helper `import_candidates` exposes the candidate-rendering logic to other resolver code while preserving the same wording, ordering, and applicability policy.

## Risks

Most risk is in span surgery and suggestion applicability. Helpers such as `find_span_of_binding_until_next_binding`, `extend_span_to_previous_binding`, `find_span_immediately_after_crate_name`, and `reduce_impl_span_to_impl_keyword` infer source edits from text around spans; malformed spans, macro expansions, nested imports, attributes, aliases, or trailing punctuation can produce bad suggestions if invariants change.

Candidate lookup risks include nondeterminism from hash-map traversal, duplicate paths through reexports, hidden or unstable external items, edition-specific path behavior, and accidental suggestions for inaccessible items. The code contains explicit sorting, deduplication, doc-hidden filtering, and stability filtering to control those risks.

Diagnostic correctness depends on resolver invariants: imports must carry accurate source declarations, module parent links must be valid, privacy/effective-visibility data must already be populated, and source maps must be able to produce snippets for machine-applicable edits. The file contains safeguards for dummy/generated spans but still has several `unreachable!`, `assert!`, and span arithmetic assumptions.

## Test and Build Signals

The file references many UI-test-shaped edge cases in comments, including duplicate nested imports, cfg diagnostics through glob reexports, path clarity, private tuple constructors, macro export root suggestions, and non-constant value suggestions. Expected validation is primarily compiler UI tests that compare emitted diagnostics, suggestions, applicability, lint levels, and notes.

Build signals include successful compilation of typed diagnostics from `errors.rs`, correct use of `rustc_errors` derive-generated APIs, and resolver integration tests that ensure delayed diagnostic queues are drained without ICEs. Because this file emits user-facing text and source edits, changes should be checked with targeted `tests/ui` suites for imports, privacy, macros, path resolution, labels, lifetimes, and edition migration diagnostics.
