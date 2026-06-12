# Research: sources/rust-clippy/clippy_lints/src/ptr/mut_from_ref.rs

## Purpose
Warns on functions that can create mutable references from immutable inputs sharing the same lifetime, especially in unsafe contexts.

## Important APIs/Data Structures
`check` inspects a function signature and optional body. `LifetimeVisitor` collects lifetimes with optional reference mutability. `get_lifetimes` is the traversal helper.

## Control Flow
For each mutable reference in the return type, the lint finds input lifetimes matching the output region. If all matching inputs are immutable references and the function is unsafe or contains unsafe code, it reports the returned mutable reference span and notes immutable input spans.

## Dependencies
Uses HIR function signatures, named bound variables, `contains_unsafe_block`, `MultiSpan`, lifetime visitors, and diagnostics.

## Integration Points
Called from `ptr/mod.rs` for trait item signatures and function bodies.

## Risks
The analysis is conservative around lifetimes embedded in generic arguments and skips cases where mutable refs or generic lifetime use make the pattern less clear.

## Test/Build Signals
Tests should cover explicit and elided lifetimes, unsafe functions, unsafe blocks, safe functions, mutable input references, generic lifetime arguments, and trait declarations.
