# Research: sources/rust/compiler/rustc_resolve/src/late/diagnostics.rs

## Purpose

`diagnostics.rs` implements the late resolver's user-facing diagnostics for unresolved names, wrong-namespace resolutions, associated-item mistakes, generic parameter recovery, label/lifetime shadowing, and lifetime elision failures. It is not the core resolver; instead it sits beside late name resolution and turns resolver state, AST context, ribs, partial resolutions, and source spans into structured `rustc_errors` diagnostics with labels, notes, import candidates, and machine-applicable or speculative suggestions.

The file is deliberately heuristic-heavy. Its main job is to explain likely intent when the raw resolver result is only "not found" or "found in the wrong namespace", including cases such as missing `self.`, missing `Self::`, enum variants used through the enum type, struct literal syntax used as a call, missing generic parameters, hidden macro-hygiene bindings, and missing lifetime specifiers.

## Important APIs and Data Structures

- `LateResolutionVisitor` extension methods are the central API surface. Public or crate-visible entry points include `smart_resolve_report_errors()`, `smart_resolve_partial_mod_path_errors()`, `find_similarly_named_assoc_item()`, `detect_and_suggest_const_parameter_error()`, `suggest_adding_generic_parameter()`, `suggestion_for_label_in_rib()`, `maybe_report_lifetime_uses()`, `emit_undeclared_lifetime_error()`, `emit_non_static_lt_in_const_param_ty_error()`, `emit_forbidden_non_static_lifetime_error()`, and `report_missing_lifetime_specifiers()`.
- `BaseError` captures the initial diagnostic message, fallback label, primary span, optional related span, expression-likeness, optional direct suggestion, and module context before specialized helpers amend the diagnostic.
- `AssocSuggestion` classifies self-type recovery candidates: fields, methods requiring `self`, associated functions, associated types, and associated constants. Its `action()` text feeds the `Self::` and `self.` suggestions.
- `TypoCandidate` distinguishes normal edit-distance typo suggestions from same-name shadowed bindings and absence of candidates.
- `MissingLifetime`, `ElisionFnParameter`, and `LifetimeElisionCandidate` describe missing or elided lifetimes and the parameter context needed to build E0106 explanations and fix suggestions.
- Helper visitors `LifetimeFinder`, `RefPrefixSpanFinder`, and `ParentPathVisitor` scan AST types to locate borrowed types for lifetime ownership suggestions or the parent path of a missing const generic argument.
- Utility helpers such as `path_to_string_without_assoc_item_bindings()`, `import_candidate_to_enum_paths()`, `mk_where_bound_predicate()`, `is_self_type()`, and `is_self_value()` support suggestion formatting and special-case rewrites.

## Control Flow

The main unresolved-path flow starts in `smart_resolve_report_errors()`. It builds a `BaseError` from the failing path, source context, span, and optional wrong-namespace `Res`, then creates a diagnostic with the error code supplied by `PathSource`. Before falling back to a generic "not found" label, it layers many targeted checks: missing pattern bindings, slice-pattern `@` recovery, range destructuring, swapped impl trait/self type, existing associated items, type-to-const-parameter mistakes, pattern matching with `let`, unresolved `Self`/`self`, doc aliases, relaxed name lookup, shadowed names, trait-object bound mistakes, typos, special E0425 cases, and cfg-stripped item notes.

`try_lookup_name_relaxed()` is the largest branch in that flow. It searches import candidates in the expected namespace, filters noisy intrinsic candidates, offers enum-type paths when a variant was found, looks for typo candidates, recovers missing `self.` or `Self::` on current fields and associated items, detects calls whose first argument is `self`, delegates wrong-namespace explanations to `smart_resolve_context_dependent_help()`, and checks whether a local binding exists in a nearby block rib.

`smart_resolve_context_dependent_help()` handles the "found something, but not valid here" cases. It suggests macro invocation with `!`, replacing `.` with `::` for item paths, struct literal or pattern syntax instead of constructor-like syntax, enum variant paths, tuple variant pattern syntax, private tuple-struct field explanations, trait-alias hints, and type-alias-as-constructor/pattern rewrites.

Generic-parameter recovery is split between `suggest_adding_generic_parameter()` and `detect_and_suggest_const_parameter_error()`. The first suggests adding a type or const parameter to the current item's generics when a bare unresolved uppercase or generic-argument-looking identifier is used. The second narrows the const-parameter case inside an `impl` self type by finding the parent ADT path, matching the missing argument position against stored struct generics, and inserting the missing `const NAME: Type` in a stable position in the impl generics.

Lifetime diagnostics have a separate flow. `maybe_report_lifetime_uses()` drains `lifetime_uses` for declared lifetime params and buffers `SINGLE_USE_LIFETIMES` or `UNUSED_LIFETIMES` lints. `emit_undeclared_lifetime_error()` emits E0261 or E0401, special-cases misspellings of `'static`, and otherwise calls `suggest_introducing_lifetime()`. `report_missing_lifetime_specifiers()` emits E0106 and delegates to `add_missing_lifetime_specifiers_label()`, which labels all missing sites, explains failed elision from function parameters, chooses an existing or synthetic lifetime name, and offers either introducing a lifetime, using an available lifetime, using `'static`, borrowing arguments, or returning owned values.

## Dependencies

This file depends heavily on `rustc_ast` nodes and visitors, especially paths, types, expressions, patterns, generic params, associated items, and where predicates. It uses `rustc_hir::def` and `Res`/`DefKind` to interpret resolver outcomes across type, value, and macro namespaces. It uses `rustc_errors` for diagnostic construction, error codes, `Applicability`, `MultiSpan`, and suggestion styles.

The implementation also relies on resolver-local state from `crate::late` and `crate::Resolver`: ribs, label ribs, lifetime ribs, `diag_metadata`, `partial_res_map`, modules, import candidate lookup, field and constructor metadata, visibility checks, doc alias attributes, struct generics, delegation function signatures, and lint buffering. Type-level context comes from `rustc_middle::ty` for inherent impl scanning, function signatures, associated items, simplified trait implementation data, and feature gates. Source rewriting depends on `rustc_span` spans, editions, hygiene contexts, desugaring kinds, edit distance utilities, and source-map snippets.

## Integration Points

`smart_resolve_report_errors()` is called by late path resolution when `smart_resolve_path_fragment` cannot produce the expected result. Its return value includes both the diagnostic and any import suggestions, so it coordinates with later import-suggestion reporting instead of emitting every candidate immediately.

The file integrates with current AST traversal metadata maintained elsewhere in late resolution: current item, impl item, function, pattern, type path, trait object, where predicate, assignment, if condition, self type, trait associated items, and impl trait processing. Many suggestions are only possible because that metadata identifies the syntactic construct surrounding the failed path.

It also bridges diagnostics to compiler-wide subsystems: buffered lints for lifetime use, feature gates for generic const items and const generics, visibility and module graph queries for constructor access, doc alias lookup for external items, macro hygiene context checks, cfg-stripped item notes, and rustfix-oriented applicability choices.

The standalone functions `signal_lifetime_shadowing()` and `signal_label_shadowing()` are direct reporting hooks used when the resolver detects shadowing during lifetime or label binding insertion.

## Risks

Diagnostic precision depends on fragile span and hygiene handling. Many suggestions splice source snippets or use `span_followed_by`, `span_through_char`, `find_ancestor_inside`, and context equality; macro expansions, generated code, or malformed recovered AST nodes can make a plausible suggestion unusable or suppress a useful one.

The file mixes resolver semantics with user-intent heuristics. A change to namespace expectations, `PathSource`, `DefKind`, constructor visibility, trait item resolution, or generic argument representation can silently make suggestions incorrect even when name resolution still works.

Applicability is a high-risk field. Some suggestions are marked `MachineApplicable`, including syntax rewrites around associated type constraints, path separators, label use, and type-alias tuple-pattern rewrites. If span selection is off by one token, rustfix could produce invalid code.

Performance can matter because typo and import recovery can scan ribs, modules, prelude candidates, enum variants, inherent impls, and trait implementation summaries. The code takes steps for determinism and filtering, but new broad searches in this file could make common unresolved-name errors expensive.

Lifetime recovery is especially subtle. It rewrites generic binders, higher-ranked lifetimes, elided refs, return-position borrowed types, slices to `Vec<T>`, `str` to `String`, and argument borrowing suggestions. Small AST-shape changes can affect whether suggestions are omitted, duplicated, or misleading.

## Test and Build Signals

Build signals are successful compilation of `rustc_resolve` and the wider compiler after changes to resolver data structures, AST variants, spans, or diagnostic types. Because this file references many unstable internal APIs, type errors usually appear quickly when those contracts move.

The most important tests are UI diagnostics and rustfix tests covering unresolved names, wrong namespace errors, enum variant suggestions, private tuple-struct constructors, macro invocation recovery, `self`/`Self` availability, doc aliases, hidden macro-hygiene identifiers, type/const generic parameter suggestions, label suggestions, lifetime shadowing, undeclared lifetimes, missing lifetime specifiers, and single-use or unused lifetime lints.

Regression signals should include both stderr output stability and applicability behavior. Cases involving macros, proc-macro spans, edition-specific `::foo` behavior, recovered parser errors, cfg-stripped items, and private re-exports need explicit coverage because they drive many of this file's guard conditions.
