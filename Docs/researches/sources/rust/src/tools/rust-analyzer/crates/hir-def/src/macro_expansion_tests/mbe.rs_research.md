# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/mbe.rs

## Purpose
`mbe.rs` is the main macro-by-example test module for declarative macros. It covers stable `macro_rules!`, unstable `macro` definitions, token mapping, repetition, fragment kinds, hygiene spans, eager expansion interactions, and many expansion-shape regressions.

## Important APIs and Data Structures
The file declares submodules `matching`, `meta_syntax`, `metavar_expr`, `regression`, and `tt_conversion`, then uses `expect_test::expect` and the shared `check` helper.

Tests use fixture directives such as `+spans+syntaxctxt`, `+syntaxctxt`, and `+tree` to assert source mapping and syntax trees in addition to expanded text. Fragment kinds covered include `ident`, `literal`, `expr`, `path`, `ty`, `pat`, `stmt`, `item`, `block`, `meta`, and `tt`.

## Control Flow
Each test defines one or more macros, invokes them, and compares expanded output. Repetition tests check separators, zero matches, nested repetition, multiple statements/items, and nesting-level errors. Fragment tests ensure captured fragments are reinserted with correct parentheses, token spacing, and parse shape. Token-mapping tests assert generated tokens carry the expected AST IDs and syntax contexts across files and nested macros.

## Dependencies
The tests depend on the macro expansion harness, declarative macro parser/expander in `hir_expand`, syntax parsing of expanded token trees, span and syntax-context machinery, and item-tree integration for macro calls that expand to items or statements.

## Integration Points
This suite is a broad integration contract for macro resolution, expansion, hygiene, token mapping, parser recovery, item-tree construction from macro output, and eager builtin interaction. It feeds into `hir-def` because expanded items and statements become inputs for name resolution and expression lowering.

## Risks
Declarative macro behavior is dense and compatibility-sensitive. Risks include wrong rule selection, incorrect repetition nesting, separator handling, fragment parsing differences by edition, bad source-map attribution, and wrong expansion category (`MacroItems` vs `MacroStmts`). Expect output with spans is especially sensitive to AST ID and syntax-context changes.

## Test/Build Signals
This file is a major regression suite for macro-by-example behavior. The most relevant build signal is running the `hir-def` macro expansion tests; span/tree failures should be reviewed carefully because they may indicate subtle hygiene or source-map regressions.
