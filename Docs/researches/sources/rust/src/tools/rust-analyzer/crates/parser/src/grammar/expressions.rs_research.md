# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/expressions.rs

## Purpose
This file parses non-atomic expression structure and statements. It provides Pratt parsing for infix/range/cast expressions, prefix and reference expressions, postfix calls/field/method/index/try expressions, let statements, expression statements, blocks contents, argument lists, path expressions, macro expressions, and record expression field lists.

## Important APIs and data structures
- `Semicolon` controls statement semicolon requirements.
- `expr`, `expr_stmt`, `stmt`, `let_stmt`, and `expr_block_contents` are the main public statement/expression APIs.
- `Restrictions` carries `forbid_structs` and `prefer_stmt` flags for ambiguous contexts.
- `current_op` maps current tokens to Pratt binding power, syntax kind, and associativity.
- `expr_bp`, `lhs`, and `postfix_expr` implement expression precedence and postfix chaining.
- `record_expr_field_list` parses struct literal fields and functional update/default syntax.

## Control flow
`stmt` handles empty statements, outer attributes, let statements, item declarations in blocks, and expression statements. `expr_bp` parses a left-hand side, then loops over operators with sufficient binding power; range expressions can omit RHS. `lhs` handles references, unary operators, full ranges, and atomic expressions. `postfix_expr` repeatedly applies calls, indexing, dot postfixes, and `?`. Path expressions can become record literals, macro calls, or plain paths.

## Dependencies
The module depends heavily on `atom.rs`, plus attributes, items, paths, patterns, types, generic args, params, and shared helpers from `grammar.rs`.

## Integration points
Almost every parser entry path touches this file. Macro expansion uses `expr`, `stmt`, and block prefix entry points. Item parsing uses expressions for const/static initializers and defaults. `atom.rs` calls back into this file for paths, record fields, and expression bodies.

## Risks
Expression parsing contains many Rust ambiguities: block expression versus statement, struct literal restrictions in conditions, float literal split recovery for tuple field access, closure/range ambiguity, and semicolon insertion behavior. Operator binding powers must stay synchronized with Rust grammar. Recovery in `record_expr_field_list` is complex and can affect destructuring assignment and struct defaults.

## Test/build signals
Inline tests cover statements, operator precedence, postfix expressions, calls, records, and many recovery paths. Parser fixture tests and macro fragment parsing are critical signals because expression parsing is used by `mbe::expect_fragment`.
