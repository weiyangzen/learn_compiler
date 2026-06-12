# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/parser.rs

## Purpose
Implements the low-level token cursor and event builder used by all grammar modules.

## Important APIs/Data Structures
`Parser` methods for lookahead, matching/eating/bumping tokens, contextual keywords, markers, errors, recovery, float splitting, and edition access. `Marker` and `CompletedMarker` implement delayed node construction.

## Control Flow
Grammar code inspects `current`/`nth`, starts markers, consumes tokens, emits errors, then completes/abandons markers. Composite punctuation is recognized from adjacent joint raw tokens, and `CompletedMarker::precede`/`extend_to` install forward-parent links.

## Dependencies
Depends on `Input`, `Event`, `SyntaxKind`, `TokenSet`, `Edition`, `DropBomb`, and the `T!` macro.

## Integration Points
Every grammar routine is built on this file. Its event stream is finalized by `event::process` into `Output`, then interspersed with trivia by `shortcuts` for textual tests.

## Risks
Marker bombs catch abandoned nodes, but forward-parent offsets, float split hacks, recovery around braces, and step-limit tuning are delicate. Composite-token matching depends exactly on `Input` jointness.

## Test/Build Signals
All parser fixtures exercise this layer. Prefix-entry tests are especially useful for verifying consumed raw-token counts and float field-access splitting.
