# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/output.rs

## Purpose
Defines the compact parser output stream, a DFS traversal over syntax tree enter/exit/token/error events coordinated with input token counts.

## Important APIs/Data Structures
`Output`, `Step`, `Output::iter`, and internal writers `token`, `float_split_hack`, `enter_node`, `leave_node`, and `error`.

## Control Flow
Processed events are packed into `u32` values using low-bit tagging; errors are stored in a side vector. Iteration decodes each word back into structured `Step` variants.

## Dependencies
Depends on `SyntaxKind` and is produced by `event::process`; consumed by `LexedStr::intersperse_trivia` and parser clients.

## Integration Points
Acts as the stable tree stream handed to syntax-tree builders and tests. `n_input_tokens` lets one syntax token represent composite punctuation spanning multiple raw input tokens.

## Risks
The bit layout assumes `SyntaxKind` fits in 16 bits and token counts fit in `u8`. Any new output event must preserve the iterator encoding and debug tree-balance invariants.

## Test/Build Signals
Indirectly validated by all parser snapshots; malformed packing shows up as wrong kinds, missing exits, incorrect composite-token spans, or error text mismatches.
