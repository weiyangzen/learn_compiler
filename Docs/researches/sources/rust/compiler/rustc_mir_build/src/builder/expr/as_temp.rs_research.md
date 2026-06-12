# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/as_temp.rs

## Purpose

`as_temp.rs` materializes a THIR expression into a fresh MIR temporary local. It is the central escape hatch for expression forms that need a concrete place or operand and controls temporary storage liveness, drops, local metadata, and deduplication in fixed temporary scopes.

## Important APIs and Data Structures

- `Builder::as_temp` wraps `as_temp_inner` in `ensure_sufficient_stack`.
- `as_temp_inner` creates or reuses a local, emits `StorageLive`, lowers the expression into that local with `expr_into_dest`, and schedules storage/value drops.
- Important data includes `TempLifetime`, `LocalDecl`, `LocalInfo`, `DropKind`, `Scope`, `ScopeData::IfThenRescope`, `fixed_temps`, and `fixed_temps_scope`.

## Control Flow

Scopes are entered explicitly before materializing the inner value. If fixed-temp deduplication is active for the same temporary lifetime, an existing temp for the expression can be reused. Otherwise a `LocalDecl` is created with the expression type, span, mutability, and context-specific `LocalInfo` such as static ref, const ref, block-tail temp, if-then-rescope temp, or boring.

Most temporaries receive a `StorageLive` statement and a scheduled storage drop. Diverging expressions such as break, continue, return, and some never-typed blocks skip unnecessary storage liveness. The expression is then lowered into the temp via `expr_into_dest`; value drops and backwards-incompatible drops are scheduled afterward when the lifetime requires them.

## Dependencies

The file depends on stack-depth protection, HIR IDs for rescope metadata, region scopes, MIR locals/statements, THIR expressions, the scope/drop scheduler, block context, and `expr_into_dest`. It threads control flow through `BlockAnd`.

## Integration Points

`as_temp` is called by `as_operand`, `as_place`, `stmt_expr`, `as_rvalue`, and call/lowering special cases whenever an expression must be frozen into a local. Because it delegates actual value construction to `expr_into_dest`, it is the practical bridge from the expression fallback cycle into concrete MIR statements.

## Risks

Temporary lifetime and drop scheduling are high-risk: a too-short lifetime invalidates operands/places, while a too-long lifetime changes drop order. Deduplicating temps is only valid in the fixed-temp scope. Diverging-expression exceptions must avoid generating meaningless liveness for locals that are never assigned. Metadata such as `BlockTailTemp` and `IfThenRescopeTemp` affects diagnostics and lints.

## Test/Build Signals

Signals include drop-order tests, temporary lifetime extension tests, block-tail diagnostics, if-then rescope behavior, constants/statics local info, diverging expressions, and deeply nested expressions that rely on `ensure_sufficient_stack`. MIR dumps should show expected `StorageLive`, assignment, and scheduled drop behavior.
