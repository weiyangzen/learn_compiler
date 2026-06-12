# Research: sources/rust-clippy/tests/ui/vec_init_then_push.rs

## Purpose
Covers vectors initialized empty and immediately populated with `push`, recommending `vec![...]` when a contiguous push sequence is clear.

## Important APIs/Data Structures
Primary lint: `clippy::vec_init_then_push`. Uses `Vec::new`, `Vec::with_capacity`, `Default::default`, `push`, `extend`, indexing, loops, and conditional control flow.

## Control Flow
`main` and helper functions create linting sequences, then demonstrate controls where capacity is meaningful, pushes are conditional, values are extended from iterators, or loops own the accumulation.

## Dependencies
Depends on standard `Vec` APIs and control-flow analysis in Clippy.

## Integration Points
Validates the lint across assignments after declaration, block-final expressions, early returns, and post-push mutation.

## Risks
A suggestion must not include conditional pushes or hide meaningful capacity planning.

## Test/Build Signals
`//@no-rustfix` indicates diagnostics are checked without applying fixes.
