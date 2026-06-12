# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/pattern.rs

## Purpose

This file completes names, constants, enum variants, struct patterns, modules, macros, and pattern keywords in Rust pattern positions. It also handles qualified paths inside patterns.

## Important APIs/Data Structures

The entry points are `complete_pattern` for unqualified pattern contexts and `complete_pattern_path` for path-style pattern completion.

Key context structures are `PatternContext`, `PatternRefutability`, `PathCompletionCtx`, and `Qualified`. The implementation also uses HIR `ScopeDef`, `AssocItem`, ADTs, enum variants, const params, and the expected type from `CompletionContext`.

## Control Flow

`complete_pattern` first offers `ref` and `mut` snippets based on the current parent pattern and existing tokens. If the pattern follows an `if` expression, it offers `else` and `else if`. Record-pattern field completion is handled elsewhere, so record patterns return early.

When name suggestion is allowed, it derives a variable name from the expected type. For refutable patterns or single-variant enums, it offers expected enum variants with paths. It then scans names in scope and filters them according to pattern legality: structs, enum variants, enums, consts, modules, function-like macros, type aliases, `Self` ADT cases, and const generic params.

`complete_pattern_path` handles qualified paths. Module qualifiers expose module scope entries; type-like qualifiers expose enum variants and associated const/type aliases; absolute paths expose crate roots; unqualified path syntax exposes path-like pattern candidates and colon keywords.

## Dependencies

The file depends on HIR scope and type APIs, `ide_db::syntax_helpers::suggest_name`, syntax pattern ASTs, and crate-local completion adders for variants, struct patterns, pattern resolutions, path resolutions, enum variants, and nameref keywords.

## Integration Points

It is invoked from `CompletionAnalysis::Name` for identifier patterns and from `NameRefKind::Path` when the path kind is pattern. It uses `ctx.expected_type` and `pattern_ctx.impl_or_trait` to prioritize useful enum variants and qualified variant paths.

## Risks

Pattern legality depends on refutability, expected type, record pattern state, and parser recovery. Over-suggesting refutable variants in irrefutable contexts can produce invalid code. Under-suggesting single-variant enum variants would reduce ergonomics. The file has a FIXME noting that qualified pattern suggestions should ideally use the matched type to add variants and auto-imports more intelligently.

## Test/Build Signals

This file has no local test module, so validation is expected through broader pattern completion tests. Useful signals include expected-type enum variant completion, `ref`/`mut` keyword insertion, record-pattern delegation, and qualified pattern paths for modules, ADTs, associated constants, and enum variants.
