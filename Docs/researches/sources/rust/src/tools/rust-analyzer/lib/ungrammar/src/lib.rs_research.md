# Research: sources/rust/src/tools/rust-analyzer/lib/ungrammar/src/lib.rs

## Purpose
Defines the public ungrammar AST model and `Grammar` parser entry point for a concrete-syntax-tree grammar DSL.

## Important APIs/data structures
Public types include `Grammar`, `Node`, `Token`, `NodeData`, `TokenData`, and `Rule`. `Rule` variants represent labeled rules, node references, token references, sequences, alternatives, optional rules, and repetitions. `Grammar` stores node and token tables and supports indexing by `Node`/`Token`.

## Control flow
`FromStr for Grammar` tokenizes the input and parses it into interned nodes and tokens. Iterators expose all node and token ids. Index impls convert ids into stored data references.

## Dependencies
Uses local `error`, `lexer`, and `parser` modules plus standard `ops` and `FromStr`.

## Integration points
The xtask grammar generator consumes `ungrammar::Grammar` and `Rule` to build rust-analyzer AST code. `ungrammar2json` serializes the same public model to JSON.

## Risks
The crate explicitly does not guarantee parser-generator properties; grammars may be ambiguous. `Node` and `Token` are index wrappers tied to a particular `Grammar` instance and must not be mixed across grammars.

## Test/build signals
The `smoke` test parses the bundled `ungrammar.ungram`, validating end-to-end lexer/parser operation on real grammar input.
