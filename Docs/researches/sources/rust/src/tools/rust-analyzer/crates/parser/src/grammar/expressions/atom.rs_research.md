# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/expressions/atom.rs

## Purpose
This file parses atomic expression forms: literals, tuples, arrays, closures, control-flow expressions, blocks, match arms, builtin compiler-like expressions, inline assembly, labels, and jump expressions.

## Important APIs and data structures
- `LITERAL_FIRST`, `ATOM_EXPR_FIRST`, and `EXPR_RECOVERY_SET` define key token sets.
- `literal` parses literal syntax.
- `atom_expr` dispatches to the correct atomic expression parser.
- `parse_asm_expr` parses `builtin#asm`, `builtin#global_asm`, and `builtin#naked_asm`.
- `match_arm_list` and `block_expr` are exported to the broader grammar and reparser.
- Private helpers cover tuples, arrays, closures, `if`, loops, `while`, `for`, `let`, `match`, labels, statement lists, and jump/control expressions.

## Control flow
`atom_expr` first accepts literals, builtin expressions, or paths, then dispatches by current token. Label handling consumes `LIFETIME_IDENT:` and requires a loop or block. Effect blocks parse modifiers followed by statement lists. Closures parse optional binders/modifiers, a closure parameter list, optional return type, and body. Match parsing consumes a scrutinee and match arm list; each arm parses attributes, pattern, guard, `=>`, expression, and optional comma.

## Dependencies
The module depends on shared expression types from its parent, `types::type_` and `for_binder`, paths, patterns, params, attributes, generic args indirectly through path expressions, and item token-tree parsing for macros.

## Integration points
`expressions.rs` delegates atom parsing here for left-hand sides. Item and reparser code use `block_expr` and `match_arm_list`. Builtin asm parsing is reused for item-level `builtin#global_asm`.

## Risks
This file has high grammar churn risk because it encodes many Rust surface forms and unstable/contextual constructs (`gen`, `do yeet`, `become`, asm variants). Inline assembly operand parsing is specialized and recovery-sensitive. Blocklike classification affects semicolon handling outside this file. Label and effect-block dispatch relies on lookahead and can misparse future keyword changes.

## Test/build signals
Inline tests cover literals, tuples, builtins, asm, arrays, closures, conditionals, loops, match arms, blocks, return/yield/break/continue, and try blocks. Parser fixture tests for these forms are the main signal; macro expansion tests also exercise atom parsing through `expr` fragments.
