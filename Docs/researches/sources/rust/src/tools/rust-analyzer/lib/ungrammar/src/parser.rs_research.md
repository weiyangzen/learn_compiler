# Research: sources/rust/src/tools/rust-analyzer/lib/ungrammar/src/parser.rs

## Purpose
Parses tokenized ungrammar input into a `Grammar` with interned node and token ids and structured `Rule` trees.

## Important APIs/data structures
`parse` is the module entry point. Internal `Parser` owns the partial `Grammar`, reversed token stack, `node_table`, and `token_table`. `DUMMY_RULE` marks declared or referenced nodes whose definitions have not been filled.

## Control flow
Top-level parsing repeatedly consumes `Node = rule` declarations. Rules parse alternatives separated by `|`, sequences of atom rules, labels via `name:Rule`, grouping with parentheses, and suffix operators `?` and `*`. Finish rejects any node left with `DUMMY_RULE`.

## Dependencies
Uses `std::collections::HashMap`, crate-local `Grammar`, `Rule`, data types, error helpers, and lexer token kinds.

## Integration points
Called from `Grammar::from_str`. xtask and `ungrammar2json` rely on the resulting rule tree shape, especially `Alt`, `Seq`, `Opt`, `Rep`, and `Labeled`.

## Risks
Duplicate rules and undefined nodes are hard errors. The parser stores tokens reversed and uses `nth_back` lookahead, which is correct but easy to misread. Leading pipe alternatives are explicitly rejected.

## Test/build signals
No parser-specific tests beyond the crate smoke parse. Downstream xtask grammar generation provides broader integration coverage by parsing rust-analyzer's grammar file.
