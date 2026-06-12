# Research: sources/rust-clippy/clippy_lints/src/casts/mod.rs

## Purpose

`casts/mod.rs` declares Clippy's cast-related lints and dispatches every cast expression to the appropriate specialized checker.

## Important APIs/Data Structures

The pass type is `Casts` with an `Msrv`. It declares many lints, including `AS_POINTER_UNDERSCORE`, `AS_PTR_CAST_MUT`, `AS_UNDERSCORE`, `BORROW_AS_PTR`, numeric cast lints, pointer cast lints, `MANUAL_DANGLING_PTR`, `NEEDLESS_TYPE_CAST`, `REF_AS_PTR`, and others. `impl_lint_pass!` registers the lint set.

## Control Flow

`check_expr` skips external macros, handles explicit `ExprKind::Cast`, rejects cfg-dependent target types, gets source and target types, and first lets `unnecessary_cast` short-circuit. It then runs literal, pointer, raw-slice, constness, method-item, null-pointer, manual-dangling, numeric, underscore, borrow/ref-as-pointer, and implicit-cast checks in a controlled order. Outside explicit casts it also checks raw ref opportunities, slice raw-parts implicit casts, pointer `.cast`, raw slice size changes, and null pointer constness methods. `check_body` runs `needless_type_cast` over whole bodies.

## Dependencies

Dependencies include Clippy config, MSRV constants, `is_hir_ty_cfg_dependant`, rustc HIR expression/type APIs, lint context, and every sibling cast module.

## Integration Points

This is the integration hub for all listed cast submodules. Ordering matters because some checks suppress later diagnostics or depend on MSRV-gated APIs.

## Risks

Risks include duplicate diagnostics, missed casts from early returns, and interactions between overlapping pointer and numeric lint families. The external-macro and cfg-dependent type guards reduce noisy or invalid diagnostics.

## Test/Build Signals

Build signals are successful compilation of all cast modules and lint registrations. Test signals should include dispatcher ordering, macro skipping, cfg-dependent targets, unnecessary-cast short-circuiting, MSRV gates, explicit and implicit pointer casts, numeric casts, and body-level needless type casts.
