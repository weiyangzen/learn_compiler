# Research: sources/rust/src/tools/rust-analyzer/crates/tt/src/storage.rs

## Purpose
This file implements the compact owned storage behind `TopSubtree`. It stores token trees in flat preorder form and compresses spans into 32-, 64-, or 96-bit representations to reduce memory usage.

## Important APIs/Data Structures
`CompressedSpanPart` stores the shared span anchor and syntax context; ranges are stored separately in `SpanStorage` implementations. `SpanStorage32`, `SpanStorage64`, and `SpanStorage96` encode text range and span-part index at increasing capacity. Internal `TokenTree<S>` stores literals, puncts, idents, and subtrees parameterized by span storage. `TopSubtreeRepr` and `TopSubtreeBuilderRepr` hold boxed slices or vectors for the active representation. `TopSubtree` owns a representation and span parts. `TopSubtreeBuilder` incrementally builds balanced flat trees.

## Control Flow
Builders start with a top subtree and reserved span-part slots for its open and close spans. Pushing tokens interns span parts, calls `ensure_can_hold`, and may upgrade storage from 32 to 64 or 96 bits. `open` records a subtree placeholder and pushes its index; `close` computes the subtree length and writes the close span. `build` asserts all subtrees are closed, fills in the top subtree length, prepends reserved span parts, and boxes the chosen representation. `build_skip_top_subtree` can replace the artificial top subtree with a single child subtree when that child covers the whole tree. `TopSubtree` exposes views, delimiter mutation, token mutation that preserves spans, AST-id rewriting, and constructors from views or serialized tokens.

## Dependencies
The file depends on `intern::Symbol`, `rustc_hash::FxBuildHasher`, `span::{Span, SpanAnchor, SyntaxContext, TextRange, TextSize}`, `indexmap::IndexSet`, and public token types from `lib.rs`.

## Integration Points
`lib.rs` exposes `TopSubtree` and `TopSubtreeBuilder` publicly while keeping storage internals private. `TtIter`, `Cursor`, display, and transformations operate on `TokenTreesView` slices produced from this storage. Macro expansion code depends on compact stable storage for large token streams.

## Risks
Span packing boundaries are performance and correctness sensitive; incorrect `can_hold` decisions can truncate ranges or indices. Representation upgrades rebuild vectors and must preserve token order and spans. Subtree balancing is enforced with panics, so callers that forget to close subtrees fail hard. `set_token` cannot change spans and asserts this invariant. Size assertions lock in memory layout expectations and may fail after type changes.

## Test/Build Signals
Important signals include tests for representation upgrades, span round-tripping, subtree length correctness, builder restore points, invisible subtree removal, delimiter span mutation, and token replacement. Compile-time `size_of` assertions provide an immediate build signal for memory regression.
