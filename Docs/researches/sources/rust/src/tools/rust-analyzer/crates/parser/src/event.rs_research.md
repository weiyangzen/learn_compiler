# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/event.rs

## Purpose
This file defines the flat event stream emitted by the parser and the processing pass that converts events plus side-table errors into an `Output` tree instruction stream. It deliberately decouples parser control flow from tree construction.

## Important APIs and data structures
- `Event` variants are `Start`, `Finish`, `Token`, `FloatSplitHack`, and `Error`.
- `Start` carries `SyntaxKind` plus optional `forward_parent` for left-recursive constructs.
- `Token` carries syntax kind and `n_raw_tokens` for glued raw-token groups.
- `Error` stores an index into the parser's error side table, keeping `Event` small.
- `process(events, errors) -> Output` lowers events into `Output`.

## Control flow
`process` iterates the event vector. For `Start`, it follows any forward-parent chain by replacing later start events with tombstones, then emits parent nodes in reverse order. `Finish` leaves a node, `Token` emits a token, `FloatSplitHack` emits a float split and tombstones the following `Finish`, and `Error` moves the message out of the side table into output.

## Dependencies
The file depends on `SyntaxKind`, the parser `Output` type, `std::mem`, and `NonZeroU32` for compact forward-parent offsets.

## Integration points
Parser marker APIs produce this event stream. Downstream tree builders consume `Output`. Grammar code indirectly depends on forward-parent handling when using `CompletedMarker::precede` for paths, binary expressions, calls, and other left-recursive shapes.

## Risks
Forward-parent processing is correctness-critical; bad offsets or non-`Start` targets cause unreachable panics or malformed trees. `FloatSplitHack` assumes the next event is `Finish`. Error side-table indices must be emitted exactly once because messages are moved out with `mem::take`.

## Test/build signals
Parser fixture tests exercise event lowering through final syntax output. Field/method access over float-looking tokens and nested path/expression tests are important signals for `FloatSplitHack` and forward-parent handling.
