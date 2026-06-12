# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/patterns.rs

## Purpose
Implements Rust pattern grammar for the rust-analyzer parser, including or-patterns, range/rest patterns, tuple/slice/record patterns, identifier bindings, reference/box patterns, macro patterns, and const block patterns.

## Important APIs/Data Structures
`pattern`, `pattern_single`, and `pattern_top_r` are the externally used entry helpers. Important local data includes `PATTERN_FIRST`, `PAT_TOP_FIRST`, `RANGE_PAT_END_FIRST`, and `PAT_RECOVERY_SET`, plus syntax node outputs such as `OR_PAT`, `RANGE_PAT`, `REST_PAT`, `IDENT_PAT`, `RECORD_PAT`, `SLICE_PAT`, and `TUPLE_PAT`.

## Control Flow
Parsing starts by optionally recognizing leading or repeated `|`, then delegates to `pattern_single_r`. Single-pattern parsing handles prefix range/rest operators before parsing an atom and then optionally wrapping it in `RANGE_PAT` when a range operator follows. Atom dispatch is token-driven and uses marker precedence to wrap paths, macros, tuple structs, records, literals, and binding forms.

## Dependencies
Depends on sibling grammar modules for expression literals and blocks, paths, attributes, item macro calls, names, and error blocks. It depends on `Parser`, `CompletedMarker`, `SyntaxKind`, `TokenSet`, `T!`, and `EOF` from the parser core.

## Integration Points
Called from top and prefix parser entry points, expression grammar constructs that need patterns, params/let/match parsing, and generated parser tests whose fixture names match the inline `// test` comments.

## Risks
The biggest risks are recovery-set drift, ambiguity between identifier bindings and path/tuple/record/macro patterns, range/rest disambiguation around `..`, and marker misuse when wrapping previously completed paths or macro calls.

## Test/Build Signals
Covered by inline generated fixtures such as `or_pattern`, `range_pat`, `dot_dot_pat`, `record_pat_field`, `tuple_pat`, `slice_pat`, `bind_pat`, `box_pat`, and `const_block_pat`; parser snapshot tests compare `.rast` output and require errors only for `err` fixtures.
