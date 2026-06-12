# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen/grammar/ast_src.rs

## Purpose
This file defines the intermediate source data used by the grammar code generator.

## Important APIs/Data Structures
`KindsSrc` contains slices of punctuation, keywords, contextual keywords, literals, tokens, nodes, enums, and edition-dependent keywords. `Edition` models Rust editions for keyword generation. `AstSrc`, `AstNodeSrc`, `AstEnumSrc`, `Field`, and `Cardinality` model generated AST wrappers.

## Control Flow
`generate_kind_src` walks grammar tokens, classifies them as literals, tokens, keywords, contextual keywords, edition-dependent keywords, or punctuation, verifies all known punctuation is used, adds reserved keywords, deduplicates/sorts lists, leaks strings for static lifetimes, and returns `KindsSrc`.

## Dependencies
It depends on `quote::ToTokens`, `proc_macro2`, `ungrammar::Grammar`, and `to_upper_snake_case` from the parent grammar module.

## Integration Points
`grammar.rs` consumes `KindsSrc` to generate `SyntaxKind` and consumes `AstSrc` structs to generate AST node/token code.

## Risks
The function deliberately leaks strings because the generator is a one-shot process. Keyword classification is hand-maintained and must track Rust edition changes. Punctuation not referenced by grammar triggers a panic.

## Test/Build Signals
Validated indirectly by `grammar.rs` codegen tests and generated syntax-kind diffs.
