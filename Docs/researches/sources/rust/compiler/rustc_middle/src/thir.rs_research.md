# Research: sources/rust/compiler/rustc_middle/src/thir.rs

## Purpose

`thir.rs` defines rustc's Typed HIR data model. THIR is a type-checked, simplified expression and pattern tree used as the bridge from HIR/typeck into MIR construction, match checking, diagnostics, and analyses that need explicit scopes, adjustments, and pattern structure.

## Important APIs/Data Structures

The `thir_with_elements!` macro creates the `Thir<'tcx>` container plus indexed node IDs for arms, blocks, expressions, statements, and parameters. `BodyTy` records whether a THIR body is a const, function, or global asm body. Core nodes are `Param`, `Block`, `Stmt`, `Expr`, `Arm`, `Pat`, and their `*Kind` enums. `ExprKind` covers simplified calls, control flow, places, literals, ADT construction, inline asm, closures, constants, pattern-only lets, and reborrows. `PatKind` covers bindings, variants, deref and deref patterns, constants, ranges, arrays/slices, or-patterns, guards, never patterns, and errors. `PatRange` and `PatRangeBoundary` implement range containment, overlap, full-range detection, formatting, and numeric/floating boundary comparison.

## Control Flow

This file is mostly structural, but it includes local traversal helpers on `Pat`. `Pat::walk` and `walk_always` recurse through immediate subpatterns using `visit::for_each_immediate_subpat`; `each_binding` extracts binding symbols, modes, types, and spans; `pat_error_reported` short-circuits on nested error patterns; and `is_never_pattern` handles nested never and or-pattern semantics. Range methods compute numeric limits from `TyCtxt`, compare boundaries with special cases for integer/char scalar leaves, and fall back to bit or APFloat comparisons for floats.

## Dependencies

The file depends on HIR IDs, spans, region scopes, MIR operation enums and constants, rustc ABI indices/sizes, inline asm types, type-system structures such as `Ty`, `AdtDef`, `GenericArgsRef`, `CanonicalUserType`, and `ScalarInt`, plus the sibling `thir::visit` module for pattern traversal. It also uses stable hashing, encoding/decoding, and type-visiting derives so THIR can participate in compiler caches and analyses.

## Integration Points

THIR is produced after type checking and consumed by MIR lowering, match usefulness/exhaustiveness, diagnostics, lints, and compiler tools that inspect typed bodies. Expression variants encode prior lowering decisions such as overloaded operators becoming `Call`, coercions becoming `PointerCoercion`, and generic reborrows becoming `Reborrow`. Pattern nodes preserve ascriptions and constant expansion metadata needed later by MIR and match diagnostics.

## Risks

Adding or changing node variants can silently break visitors, MIR lowering, diagnostics, or pattern exhaustiveness if traversal and lowering are not updated together. Range handling is performance-sensitive for large matches and must preserve signed integer ordering, float partial ordering, and inclusive/exclusive boundary semantics. `PatRangeBoundary::to_bits` assumes numeric types, so callers must uphold construction invariants.

## Test/Build Signals

Build signals include successful compilation of THIR lowering, MIR construction, match checking, and stable-hash size assertions for 64-bit targets. Test signals should include UI and MIR tests for method/operator lowering to calls, struct update/default fields, let-else, let chains, guards, deref patterns, pin patterns, range containment and overlap, inline asm operands, closures/upvars, unsafe binder expressions, and error-pattern suppression.
