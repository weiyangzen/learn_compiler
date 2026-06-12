# Research: sources/rust/src/tools/rust-analyzer/crates/tt/src/lib.rs

## Purpose
This is the public facade for the `tt` crate. It defines rust-analyzer's token-tree API, formatting/debugging behavior, literal parsing, tree views, and transformation helpers over the compact storage implemented in `storage.rs`.

## Important APIs/Data Structures
Core public types are `TokenTree`, `Leaf`, `Literal`, `Punct`, `Ident`, `Subtree`, `Delimiter`, `DelimiterKind`, `DelimSpan`, `Spacing`, `TokenTreesView`, `SubtreeView`, `TopSubtree`, `TopSubtreeBuilder`, `TtIter`, and `TtElement`. `IdentIsRaw` tracks raw identifiers. `LitKind` classifies numeric, string, byte, C string, raw, and error literals. `TransformTtAction` and `transform_tt` provide tree rewriting. `pretty` and `Display` implementations turn token trees back into source-like text.

## Control Flow
`TokenTreesView` dispatches across compact storage variants, creates iterators/cursors, slices views, strips invisible top subtrees, splits on callbacks, and exposes first/last spans. `SubtreeView` assumes the first entry covers the full tree and provides access to the top delimiter and children. `token_to_literal` tokenizes a text literal with rustc lexer rules, derives kind and suffix, and falls back to `LitKind::Err` for invalid cases. `pretty` recursively prints flat storage while consuming subtree spans from the slice. `transform_tt` serializes a tree to public tokens, walks it with a subtree stack, splices replacements, updates ancestor lengths, and rebuilds a `TopSubtree`.

## Dependencies
The file depends on `arrayvec`, `intern::Symbol`, `stdx` helpers, `span::Span`, `text_size`, crate modules `buffer`, `iter`, and `storage`, and either `ra_ap_rustc_lexer` or `rustc_lexer` depending on the `in-rust-tree` feature.

## Integration Points
This crate is the token-stream boundary for macro expansion, parser helpers, proc-macro conversion, and code generation inside rust-analyzer. `TopSubtree` is the owned form used by producers, while `TokenTreesView` and `SubtreeView` are the borrowed forms used by parsers and transformers.

## Risks
Flat storage invariants are central: subtree lengths must include all descendants but not the subtree header, and the top subtree must cover the entire owned tree. Literal parsing must stay aligned with rustc lexer changes. Pretty-printing is approximate and spacing-sensitive, especially for `JointHidden`. `transform_tt` skips newly inserted replacement tokens by design, which callers must account for.

## Test/Build Signals
Signals should include literal kind/suffix tests, display/pretty tests for spacing and delimiters, subtree view invariants, `transform_tt` replacement/removal behavior, and macro expansion tests that use these APIs indirectly. Feature builds with and without `in-rust-tree` validate the lexer selection path.
