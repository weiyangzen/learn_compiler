# Research: sources/rust/compiler/rustc_hir_analysis/src/hir_ty_lowering/cmse.rs

## Purpose

`cmse.rs` validates Rust function signatures that use ARM CMSE ABIs. It checks `extern "cmse-nonsecure-call"` and `extern "cmse-nonsecure-entry"` restrictions early enough for rustc to emit targeted diagnostics before LLVM reports lower-level ABI errors.

## Important APIs and Data Structures

- `validate_cmse_abi` is the entry point. It receives `TyCtxt`, diagnostics, the HIR item/type id, the `ExternAbi`, and the lowered polymorphic function signature.
- `is_valid_cmse_inputs` checks whether function inputs fit in the available argument registers and emits `CmseInputsStackSpill` for arguments that would spill.
- `is_valid_cmse_output` checks whether the return type fits in the CMSE output registers and emits `CmseOutputStackSpill` or `CmseImplTrait`.
- `is_valid_cmse_output_layout` accepts return layouts up to 4 bytes and transparent 64-bit scalar wrappers for `i64`, `u64`, and `f64`; other 8-byte aggregate layouts are rejected.
- `should_emit_layout_error` filters layout errors so this module only reports CMSE-relevant generic layout failures.

## Control Flow

`validate_cmse_abi` first determines whether the ABI is one of the CMSE ABIs. `cmse-nonsecure-call` is only valid on function pointer types; if the HIR node is not a function pointer, E0781 is emitted and validation stops. `cmse-nonsecure-entry` expects a function signature and returns early for invalid contexts or C-variadic functions, leaving those cases to other diagnostics.

Input validation erases and anonymizes regions, walks lowered input types zipped with HIR input spans, asks layout for each fully monomorphized type, and accumulates ABI register use with alignment rounding. Any argument whose cumulative usage exceeds 16 bytes is reported as stack-spilling. Output validation similarly erases regions, rejects `impl Trait` output for `cmse-nonsecure-entry`, handles inference/layout failures, computes the return layout, and rejects return types that cannot be register-returned under the CMSE rules.

## Dependencies

The file depends on `rustc_abi::ExternAbi`, `rustc_middle::ty` signatures and layout queries, `LayoutCx`, `LayoutError`, HIR function declarations and spans, `DiagCtxtHandle`, and custom diagnostics in `crate::errors`. It uses `TypingEnv::fully_monomorphized()` because ABI layout validation requires concrete layout information.

## Integration Points

This module is called from HIR type lowering or signature validation after a function signature has been lowered to `ty::PolyFnSig`. It bridges source-level HIR spans with middle-level layout queries so diagnostics can point at individual input types or return positions. It also coordinates with other ABI validation by deliberately returning early for non-CMSE ABIs, invalid uses handled elsewhere, C-variadic CMSE entries, and layout errors not owned by this module.

## Risks

The register-fit model is architecture-specific and must stay aligned with LLVM/backend CMSE ABI enforcement. Layout queries can create cycles or generic-layout errors if invoked on opaque or inferred types, so the code explicitly handles `impl Trait`, inference, and `TooGeneric` cases. The input accumulation logic depends on 4-byte register granularity and alignment rounding; small changes can alter which argument gets blamed for spilling.

## Test and Build Signals

Important signals are UI tests for invalid `cmse-nonsecure-call` placement, CMSE input stack spills, CMSE output stack spills, `impl Trait` returns on `cmse-nonsecure-entry`, generic layout failures, and c-variadic early exits. Build signals include successful compilation on targets/configurations that expose CMSE ABIs and no duplicate diagnostics with LLVM or other rustc ABI checks.
