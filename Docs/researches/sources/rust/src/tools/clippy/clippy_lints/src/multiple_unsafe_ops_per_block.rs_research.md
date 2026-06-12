# Research: sources/rust/src/tools/clippy/clippy_lints/src/multiple_unsafe_ops_per_block.rs

## Purpose
Implements `MULTIPLE_UNSAFE_OPS_PER_BLOCK`, requiring each unsafe block to contain at most one unsafe operation.

## Important APIs/Data Structures
`UnsafeExprCollector` visits expressions inside one unsafe block, storing a map from operation span to explanatory message. It carries `TyCtxt` and current `TypeckResults`, updating typeck results when visiting nested bodies.

## Control Flow
`check_block` filters to non-expanded unsafe blocks, collects unsafe expressions, sorts them, and lints if more than one operation is present. The visitor detects inline asm, union field access, mutable static access/modification, raw pointer dereference, unsafe function calls, unsafe method calls, and macro calls expanding to unsafe operations. Inner unsafe blocks are skipped for their own lint pass.

## Dependencies
Uses HIR visitors, type checking, rustc safety metadata, Clippy await desugaring, expression kinds, `FxHashMap`, and diagnostics.

## Integration Points
Registered as a late block lint. It complements `undocumented_unsafe_blocks` and `unused_unsafe` by encouraging one documented operation per block.

## Risks
Unsafe operation classification must match rustc semantics, including raw pointer to union fields and await desugaring. Macro expansion spans are coalesced to callsites, hiding operation count inside macros by design.

## Test/Build Signals
Tests should cover every detected unsafe operation, inner unsafe blocks, macro-expanded unsafe operations, async/await, mutable static assignment, union field reads, raw address-of union fields, nested bodies, and one-operation blocks.
