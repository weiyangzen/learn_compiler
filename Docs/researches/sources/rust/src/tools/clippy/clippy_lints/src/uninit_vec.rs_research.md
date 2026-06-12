# Research: sources/rust/src/tools/clippy/clippy_lints/src/uninit_vec.rs

## Purpose
This lint detects adjacent `Vec` initialization/reservation followed by unsafe `set_len` that creates uninitialized or out-of-bounds elements.

## Important APIs/Data Structures
The pass is `UninitVec`. Helpers include `handle_uninit_vec_pair`, `extract_init_or_reserve_target`, `extract_set_len_self`, `is_reserve`, `TargetVec`, and `VecLocation`.

## Control Flow
`check_block` scans adjacent statement pairs and a final statement plus tail expression in the same syntax context. For each pair, it extracts a target vector from `Vec::new`, `default`, `with_capacity`, assignment, or `reserve`, extracts a subsequent `set_len` receiver from direct or unsafe-block-wrapped calls, verifies both refer to the same location, and lints either uninitialized values after capacity reservation or out-of-bounds length after empty initialization.

## Dependencies
It depends on Clippy higher-level `VecInitKind`, `get_vec_init_kind`, `SpanlessEq`, lint allow checks, integer literal helpers, vector diagnostic items, `is_uninit_value_valid_for_ty`, and HIR block/statement shapes.

## Integration Points
This standalone `LateLintPass` operates locally inside each block. It intentionally allows `#[allow]` on the enclosing unsafe block through the `maybe_set_len` HIR ID.

## Risks
The lint only checks directly adjacent statements, so non-adjacent flows are missed. Expression equality for assigned/reserved targets is structural and may miss aliases. It suppresses macro-context mismatches to avoid false positives.

## Test/Build Signals
Tests should cover `new`, `default`, `with_capacity`, assignment, `reserve`, unsafe block wrapping, `set_len(0)` suppression, `MaybeUninit` element types, adjacent and non-adjacent statements, and allow attributes. Build risk comes from HIR statement/block and vector-init helper changes.
