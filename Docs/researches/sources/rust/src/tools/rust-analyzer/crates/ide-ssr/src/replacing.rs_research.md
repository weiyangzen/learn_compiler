# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/replacing.rs

## Purpose
This file renders replacement templates for accepted SSR matches and produces text edits. It substitutes placeholders with matched source text, applies nested replacements inside placeholders, renders paths for the destination context, preserves ignored comments, and adds parentheses when needed to avoid precedence-induced placeholder splitting.

## Important APIs/data structures
The main API is `matches_to_edit(db, matches, file_src, rules) -> TextEdit`. `ReplacementRenderer` carries the database, match info, source text, rule list, selected rule, output string, placeholder-token ranges, placeholder tokens requiring parentheses, and edition.

## Control flow
`matches_to_edit` delegates to `matches_to_edit_at_offset`, which creates a `TextEdit` replacement for every top-level match range. `render_replace` selects the match's rule/template and renders the template tree. `render_node` emits pre-rendered module paths when the matcher resolved template paths for the match location. `render_token` substitutes placeholders from the original source range, applies explicit `&`, `&mut`, and `*` when UFCS receiver matching captured implicit autoref/autoderef, recursively applies inner `TextEdit`s inside placeholder text, and records output ranges for precedence checking. After a first render, `maybe_rerender_with_extra_parenthesis` reparses the output as the template kind, identifies placeholder ranges that were split, and rerenders with parentheses.

## Dependencies
The module depends on `hir::db::ExpandDatabase`, `ide_db::text_edit::TextEdit`, `syntax` nodes/tokens/ranges, `parser::Edition`, `itertools::Itertools`, local `fragments`, local `Match`/`SsrMatches`, and `ResolvedRule`.

## Integration points
`MatchFinder::edits` groups matches by file and calls this module. It consumes match data produced by `matching.rs` and nesting decisions from `nester.rs`. Rendered template paths are produced during matching using `resolving.rs` data and are displayed here for the concrete match edition.

## Risks
String slicing uses original placeholder byte ranges, so range/file correctness is critical. Recursive inner edits must use offsets relative to the placeholder text. Parentheses detection only reparses expressions/items, so other fragment kinds may not get the same protection. Comment preservation appends ignored comments after the replacement, which may not always preserve intended formatting. Autoref/autoderef reconstruction depends on accurate matcher metadata.

## Test/build signals
Visible signals in the listed files include the local `matching.rs` end-to-end test, which reaches `MatchFinder::edits`, and crate-level tests declared from `lib.rs`. Build signals include compatibility with `TextEdit` builder APIs, syntax parser fragment APIs, and the `Match` fields populated by `matching.rs`.
