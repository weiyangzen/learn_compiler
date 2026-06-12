# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/parsing.rs

## Purpose
This file parses textual SSR rules and search patterns. It splits rules around `==>>`, tokenizes Rust-like pattern text, recognizes placeholders and constraints, converts placeholders into stand-in identifiers, and generates parsed syntax trees for every supported Rust fragment kind.

## Important APIs/data structures
`ParsedRule` stores placeholder maps, parsed search syntax, and optional parsed replacement syntax. `RawPattern` stores `PatternElement` tokens and placeholders. `PatternElement`, `Token`, `Placeholder`, `Var`, `Constraint`, and `NodeKind` model the tokenized SSR language. Public `FromStr` implementations are provided for `SsrRule`, `SsrPattern`, and `RawPattern`; `NodeKind` currently supports `literal`.

## Control flow
`SsrRule::from_str` validates exactly one delimiter, parses raw pattern/template, builds parsed rules, and validates replacement placeholder references. `ParsedRule::new` turns raw patterns into Rust source with stand-ins, tries expression/type/item/pattern/statement fragment parsing, and pairs compatible pattern/template fragments. `RuleBuilder::build` rejects completely invalid rules and filters ambiguous rules so path-containing patterns use only path-containing parses. `parse_pattern` tokenizes the source and replaces `$name` or `${name:constraints}` placeholders, rejecting repeated placeholder names. Constraint parsing supports `kind(...)` and nested `not(...)`.

## Dependencies
The parser depends on `parser::LexedStr`, `parser::Edition::CURRENT`, `syntax` token kinds and `SyntaxNode`, `ide_db` hash maps/sets, local `fragments` parsing helpers, and local `SsrError` macros.

## Integration points
Rule parsing feeds `resolving.rs`, `matching.rs`, and `replacing.rs`. Placeholder stand-in names let ordinary Rust parsing accept SSR placeholders. Replacement validation prevents `replacing.rs` from seeing undefined or constrained replacement placeholders. Search-only parsing is used by `MatchFinder::add_search_pattern`.

## Risks
Placeholder names must be unique within a pattern, so repeated placeholders cannot express equality constraints. Placeholder stand-in names could theoretically collide with real identifiers of the same generated form. The path-containing rule filter is important for semantic correctness but can surprise users when a pattern parses multiple ways. Constraint support is intentionally small, and replacement placeholders cannot carry constraints.

## Test/build signals
The local `parser_happy_case` unit test verifies token and placeholder parsing for a simple rule. Build and crate-level test signals should cover invalid rule handling, fragment ambiguity, constraints, path filtering, and replacement validation through callers of the `FromStr` implementations.
