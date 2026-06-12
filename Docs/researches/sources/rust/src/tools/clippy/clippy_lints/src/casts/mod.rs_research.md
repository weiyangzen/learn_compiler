# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/mod.rs

## Purpose
This module declares the cast-related lint set and orchestrates all expression and body checks for casts in Clippy.

## Important APIs/data structures
It declares all cast lint IDs with `declare_clippy_lint!`, registers them through `impl_lint_pass!(Casts => [...])`, and defines `pub struct Casts { msrv: Msrv }` with `Casts::new(conf)`. Submodules implement focused checks for pointer, numeric, function, slice, and unnecessary cast patterns.

## Control flow
`LateLintPass::check_expr` first skips external macro spans. For explicit `ExprKind::Cast`, it rejects cfg-dependent target HIR types, resolves source and target types, and runs checks in a deliberate order: `unnecessary_cast` can short-circuit, then char/slice/pointer/method/null checks, then numeric truncation/wrap/precision/sign/lossless/function checks, then inferred-target and borrow/reference-pointer checks. Outside explicit casts, it also checks implicit raw-pointer conversions, pointer `.cast`, raw slice cast chains, null pointer cast methods, and body-level `needless_type_cast` in `check_body`.

## Dependencies
The module depends on Clippy config and MSRV handling, rustc HIR expression forms, typeck results, lint pass infrastructure, and every `casts/*` submodule.

## Integration points
This is the central integration point for all listed cast check files. It controls duplicate suppression, MSRV gating, and which lints see only explicit casts versus all expressions or whole bodies.

## Risks
Ordering matters: `unnecessary_cast` returning true suppresses later explicit-cast checks, and `borrow_as_ptr` suppresses `ref_as_ptr` when it emits. Adding new checks can create duplicate or contradictory suggestions if not ordered carefully.

## Test/build signals
Regression tests should cover each lint individually and interactions between overlapping pointer/reference/numeric lints. Build signals include successful lint registration and consistency between declared lints and submodule calls.
