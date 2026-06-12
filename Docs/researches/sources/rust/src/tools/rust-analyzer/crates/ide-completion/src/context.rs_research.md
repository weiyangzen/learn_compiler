# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/context.rs

## Purpose

This file defines `CompletionContext`, the central semantic and syntactic context object used by all completion producers. It also defines the analysis result enums and context structs that classify what kind of completion site the cursor is in: names, name refs, paths, patterns, types, lifetimes, dot access, strings, attributes, cfg predicates, and macro segments.

## Important APIs/Data Structures

Major enums and structs include `PatternRefutability`, `Visible`, `QualifierCtx`, `PathCompletionCtx`, `PathKind`, `AttrCtx`, `PathExprCtx`, `TypeLocation`, `TypeAscriptionTarget`, `ItemListKind`, `Qualified`, `PatternContext`, `ParamContext`, `LifetimeContext`, `LifetimeKind`, `NameContext`, `NameKind`, `NameRefContext`, `NameRefKind`, `CompletionAnalysis`, `DotAccess`, `DotAccessKind`, `DotAccessExprCtx`, `BreakableKind`, `ParamKind`, `CompletionContext`, and `CompleteSemicolon`.

Important methods include `PathCompletionCtx::is_trivial_path`, `PathCompletionCtx::required_thin_arrow`, `TypeLocation` predicates for lifetimes/consts/types/self type, `CompletionContext::source_range`, `famous_defs`, visibility and stability helpers, `traits_in_scope`, `iterate_path_candidates`, `process_all_names`, `process_all_names_raw`, and `CompletionContext::new`.

## Control Flow

`CompletionContext::new` builds the context for a file position. It parses the original file, reparses a fake file with `raCompletionMarker` inserted, chooses the left-biased original token, rejects invalid single-colon path states, and delegates detailed syntax analysis to `expand_and_analyze`.

After analysis, it computes semantic scope at the possibly macro-expanded token, crate/module/function, edition, nightly status, locals, module depth, excluded traits and flyimport entries, and semicolon-completion policy. It then constructs `CompletionContext` plus a `CompletionAnalysis` variant describing the completion site.

The helper methods filter scope entries for hidden docs, visibility, private editable crates, stability, internal nightly features, operator traits, notable traits, and duplicate associated path candidates. `source_range` computes the replacement range for identifiers, lifetimes, underscores, integer literals, and empty positions.

## Dependencies

The file depends on base-db toolchain channel, HIR semantics and definitions, ide-db root database, famous defs, syntax helpers, syntax AST and token APIs, itertools, and the sibling `context::analysis` module for cursor classification.

## Integration Points

Every completion producer consumes `CompletionContext` and usually one of the analysis context structures defined here. This file is the bridge between syntax recovery, macro expansion, semantic HIR lookup, user configuration, and rendering decisions.

It also supplies policy used throughout completion: `process_all_names` hides doc-hidden items and carries doc aliases; `check_stability` suppresses unstable/internal features when appropriate; `is_visible` controls private editable completions; and `iterate_path_candidates` deduplicates associated items across visible traits.

## Risks

This is a high-blast-radius file. Incorrect fake-token analysis, macro mapping, or source-range calculation can break many unrelated completions. Visibility and stability filtering must match rust-analyzer policy, including editable private crates and internal nightly features. Semicolon/comma completion depends on syntax ancestry and can easily produce bad edits in match arms, blocks, closures, arrays, args, or macros.

The context enums are shared contracts with many producers, so changes to their meaning must be coordinated with completion modules such as type, pattern, use, vis, postfix, record, snippet, and trait impl completion.

## Test/Build Signals

The file has a separate `context::tests` module not included here and is indirectly covered by nearly every completion test. Important signals include macro-expanded completion, invalid colon suppression, lifetime source ranges, private editable visibility, doc-hidden filtering, unstable feature filtering, associated item deduplication, semicolon/comma insertion, and correct `CompletionAnalysis` classification for all path/name/lifetime/string/attribute cases.
