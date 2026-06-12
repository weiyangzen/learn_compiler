# Research: sources/rust-clippy/clippy_lints/src/slow_vector_initialization.rs

## Purpose
Implements the `SLOW_VECTOR_INITIALIZATION` performance lint. It detects patterns that allocate an empty or capacity-reserved vector and then zero-fill it with `resize` or `extend(repeat(0).take(len))`, recommending `vec![0; len]`.

## Important APIs/Data Structures
`VecAllocation` records the local vector id, allocation expression, and size state. `InitializedSize` distinguishes known sizes from `Vec::new()` cases where size is inferred from the later fill call. `InitializationType` identifies slow `Extend` and `Resize` forms. `VectorInitializationVisitor` walks the enclosing block after the allocation to find the immediate fill.

## Control Flow
`check_stmt` handles `let mut v = Vec::new()` and `let mut v = Vec::with_capacity(n)`. `check_expr` handles reassignment to an existing local. `as_vec_initializer` recognizes `Vec::new` and `Vec::with_capacity`, including `vec![]` while ignoring most macro expansions. `search_initialization` visits the enclosing block and records the first matching resize/extend statement after allocation. `emit_lint` replaces the allocation-through-fill span with `vec![0; len]`.

## Dependencies
The lint depends on HIR visitors, diagnostic item recognition for vector and iterator APIs, `SpanlessEq` for comparing length expressions, integer literal recognition, block lookup, macro-root matching, and comment detection to downgrade suggestion applicability.

## Integration Points
It integrates with Clippy's late lint framework and the standard `Vec`/`iter::repeat` diagnostic items. It carefully limits the search to the nearby block sequence after allocation to preserve semantics.

## Risks
The lint is intentionally pattern-based and may miss semantically equivalent initialization performed through aliases or helper functions. It must avoid macro-generated expressions and spans containing comments for safe automatic fixes. It only covers zero-fill patterns.

## Test/Build Signals
No inline tests are present. UI tests should cover `Vec::new`, `Vec::with_capacity`, reassignment, `resize`, `extend(repeat(0).take(_))`, capacity-based lengths, comments in replacement spans, macro-origin cases, and nonzero fills.
