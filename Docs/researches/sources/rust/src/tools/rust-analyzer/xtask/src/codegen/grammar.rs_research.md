# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen/grammar.rs

## Purpose
This file generates rust-analyzer syntax kinds, AST token wrappers, and AST node wrappers from `crates/syntax/rust.ungram`.

## Important APIs/Data Structures
Key functions are `generate`, `generate_tokens`, `generate_nodes`, `generate_syntax_kinds`, `lower`, `lower_rule`, and normalization passes such as `deduplicate_fields`, `extract_enums`, `extract_struct_traits`, and `extract_enum_traits`. It uses `AstSrc`, `AstNodeSrc`, `AstEnumSrc`, `Field`, `Cardinality`, and `KindsSrc` from `ast_src.rs`.

## Control Flow
`generate` parses the grammar, lowers it to an AST source model, derives syntax-kind source lists, generates three Rust files, and checks or writes them. Lowering classifies alternatives of nodes as enums, extracts fields from rules, recognizes separated lists, deduplicates fields, replaces complete enum variant sets with enum fields, extracts shared AST traits, sorts output, and formats generated code.

## Dependencies
It depends on `ungrammar`, `quote`, `proc_macro2`, `itertools`, `either`, `stdx::panic_context`, shared codegen helpers, and project filesystem paths.

## Integration Points
Outputs are `crates/parser/src/syntax_kind/generated.rs`, `crates/syntax/src/ast/generated/tokens.rs`, and `crates/syntax/src/ast/generated/nodes.rs`. Parser and syntax crates rely on these generated APIs.

## Risks
The generator encodes many naming and trait extraction conventions. Grammar syntax changes can silently alter public AST methods. Some fields are manually excluded as "manually implemented", so omissions need review. Generated macro formatting has a post-rustfmt patch step.

## Test/Build Signals
The inline test calls `generate(true)`. `cargo test -p xtask` or `cargo xtask codegen grammar --check` verifies generated files are current.
