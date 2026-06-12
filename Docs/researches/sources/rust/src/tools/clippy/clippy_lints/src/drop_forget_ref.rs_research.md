# Research: sources/rust/src/tools/clippy/clippy_lints/src/drop_forget_ref.rs

## Purpose
This module implements `DROP_NON_DROP`, `FORGET_NON_DROP`, and `MEM_FORGET`, warning on suspicious `std::mem::drop` or `std::mem::forget` calls depending on whether the argument needs drop.

## Important APIs/Data Structures
`DropForgetRef` is a `LateLintPass`. Constants `DROP_NON_DROP_SUMMARY` and `FORGET_NON_DROP_SUMMARY` provide diagnostic text. Helper `is_single_call_in_arm` recognizes an idiomatic `drop(function_call())` as a whole match-arm body.

## Control Flow
`check_expr` matches calls resolving to diagnostic names `mem_drop` or `mem_forget`, obtains the argument type, and filters cases already covered by rustc-uplifted reference/copy lints. `drop` on values without `Drop`, must-use calls, must-use types, or single call arms emits `DROP_NON_DROP`; `forget` on drop-needing values emits `MEM_FORGET`; `forget` on non-drop values emits `FORGET_NON_DROP`.

## Dependencies
The lint depends on HIR call resolution, diagnostic names, type drop analysis, copy analysis, must-use helpers, lang item checks for `ManuallyDrop`, and Clippy diagnostics.

## Integration Points
It overlaps intentionally with rustc lints for dropping/forgetting references or copy types and exits early for those cases. It complements resource-leak and suspicious-drop lint coverage in Clippy.

## Risks
`needs_drop` and must-use analysis can be context sensitive. The match-arm exception avoids warning on a known idiom but may miss questionable drops in that exact shape.

## Test/Build Signals
Tests should cover drop/forget on plain non-Drop structs, Drop types, types with Drop fields, references, Copy types, `ManuallyDrop`, must-use function results, must-use types, and match-arm single-call bodies.
