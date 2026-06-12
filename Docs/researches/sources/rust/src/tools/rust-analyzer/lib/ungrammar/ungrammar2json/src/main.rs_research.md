# Research: sources/rust/src/tools/rust-analyzer/lib/ungrammar/ungrammar2json/src/main.rs

## Purpose
Implements the `ungrammar2json` command-line converter from stdin ungrammar text to stdout JSON.

## Important APIs/data structures
Uses `Grammar` and `Rule` from `ungrammar` and `write_json::Object`/arrays to emit nested JSON. Functions are `main`, `try_main`, `read_stdin`, `grammar_to_json`, and `rule_to_json`.

## Control flow
`main` prints errors and exits 101 on failure. `try_main` rejects extra arguments with usage text, reads stdin, parses a `Grammar`, serializes each node rule to JSON, and prints the buffer. `rule_to_json` recursively maps each `Rule` variant to an object key.

## Dependencies
Uses standard `env`, `io::Read`, and `process`, plus `ungrammar` and `write-json`.

## Integration points
Consumes the public `ungrammar` API and can be used by non-Rust tooling or tests that need grammar structure.

## Risks
The command silently returns success after printing usage when arguments are present. JSON shape is structural but not versioned. Deep grammars recurse through `rule_to_json`.

## Test/build signals
No local tests. Practical validation is `ungrammar2json < grammar.ungram > grammar.json` and JSON consumers accepting the output.
