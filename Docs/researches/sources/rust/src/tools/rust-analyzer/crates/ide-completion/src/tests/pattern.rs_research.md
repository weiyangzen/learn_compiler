# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/pattern.rs

## Purpose
This file tests completions in pattern positions, including `let` bindings, match arms, function and method parameters, closure parameters, record patterns, enum variants, associated constants, aliases, and patterns inside macros. It distinguishes refutable from irrefutable contexts.

## Important APIs/data structures
The tests use `expect_test::expect` with `check`, `check_edit`, and `check_with_base_items`. The fixtures cover `ast::Pat`-like contexts such as identifier patterns, wildcard patterns, `ref`/`mut`, tuple and record destructuring, enum variant paths, associated const paths, type aliases, parameter patterns, and rest patterns.

## Control flow
The harness computes completions at `$0` in a pattern context and compares a snapshot or edit result. Test groups progress from simple binding keywords to semantic pattern suggestions: visible fields, enum variants, macro-call fragments, function parameter destructuring, alias traversal, unstable item filtering, keyword spacing, suggested binding names, and module privacy.

## Dependencies
The suite depends on parser recovery for partial patterns, HIR type inference for expected pattern types, enum/variant resolution, record field visibility, alias normalization, macro expansion, and snippet generation for variants and destructuring forms. It also relies on stability metadata and privacy checks.

## Integration points
Pattern completion integrates type-directed suggestions with syntax-specific insertion. It is used when writing match arms, destructuring function parameters, and record/enum patterns. The tests connect completion context analysis with expected-type inference, field privacy, enum variant lookup, and keyword completion.

## Risks
Pattern contexts are easy to confuse with expression or type contexts, especially in function parameters and macros. Incorrect refutability handling can offer variants where only bindings are valid or omit variants in match arms. Alias and associated-constant completion require semantic resolution that may shift with HIR changes. Edit snippets must avoid adding delimiters when the user already typed them.

## Test/build signals
Focused cases include `wildcard`, `ident_rebind_pat`, `refutable`, `irrefutable`, `in_param`, `only_fn_like_macros`, record field pattern tests, enum qualified/unqualified tests, function/closure parameter tests, `completes_enum_variant_pat`, `completes_associated_const`, alias tests, unstable item tests, `add_space_after_mut_ref_kw`, and `suggest_name_for_pattern`.
