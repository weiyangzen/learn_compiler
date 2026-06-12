# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/shortcuts.rs

## Purpose
Bridges text lexing and abstract parser output by converting `LexedStr` to `Input` and reinserting trivia into parser output.

## Important APIs/Data Structures
`StrStep`, `LexedStr::to_input`, and `LexedStr::intersperse_trivia`.

## Control Flow
`to_input` drops trivia, records jointness, and maps identifiers to contextual keyword side data. `intersperse_trivia` walks output steps with a small state machine so leading comments/whitespace attach to appropriate nodes.

## Dependencies
Depends on `LexedStr`, `Input`, `Output::Step`, `SyntaxKind`, and `Edition`.

## Integration Points
Used by tests and by any caller that wants a text-preserving syntax tree stream rather than raw token-only output.

## Risks
Trivia attachment affects doc comments and snapshot structure. Float splitting emits synthetic name references and dots, so it must stay synchronized with `Parser::split_float` and `Output::FloatSplit` semantics.

## Test/Build Signals
Validated through all parser snapshots, especially doc-comment attachment, shebang/frontmatter, composite operators, and field accesses like `foo.0.1`.
