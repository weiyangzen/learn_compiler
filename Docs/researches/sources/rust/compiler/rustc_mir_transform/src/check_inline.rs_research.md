# Research: sources/rust/compiler/rustc_mir_transform/src/check_inline.rs

## Purpose
This lint checks that functions or closures annotated with `#[rustc_force_inline]` are not intrinsically impossible to MIR-inline based on their own definition.

## Important APIs/data structures
`CheckForceInline` implements `MirLint`. Public helper functions `is_inline_valid_on_fn` and `is_inline_valid_on_body` return `Result<(), &'static str>` reason strings. The file uses `InlineAttr::Force`, codegen function attributes, HIR attribute lookup via `find_attr!`, and MIR `TerminatorKind::TailCall`.

## Control flow
The lint runs only for local function-or-closure owners. It extracts the force-inline attribute span, then checks function-level disqualifiers followed by body-level disqualifiers. Function-level checks reject `#[rustc_no_mir_inline]`, C variadic functions or closures, cold functions, and intrinsics. Body-level checks reject functions containing tail-call terminators. Any failure emits `InvalidForceInline` with the attribute span, callee span/name, and reason.

## Dependencies
It depends on HIR owner classification, codegen attributes, type/signature queries, attribute lookup, and MIR terminator inspection.

## Integration points
The helper functions are reusable by the MIR inliner and by this diagnostic pass. The lint is conservative for intrinsic fallback bodies because this stage does not know whether codegen will replace the intrinsic.

## Risks
Reason strings are user-facing diagnostics, so additions must stay clear and stable. The body-level rule currently only checks tail calls; caller-specific invalidity is intentionally out of scope. Incorrectly accepting variadic or intrinsic bodies could make `rustc_force_inline` promises fail later.

## Test/build signals
UI tests should cover force-inline on cold functions, C variadics, closures, intrinsics, `rustc_no_mir_inline`, and functions containing explicit tail calls. Passing cases should include ordinary force-inline functions without disqualifying terminators.
