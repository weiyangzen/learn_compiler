# Research: sources/rust/compiler/rustc_codegen_gcc/src/errors.rs

## Purpose

`errors.rs` defines diagnostic structs for GCC-backend-specific errors. These structs let backend code emit rustc diagnostics with stable messages and spans.

## Important APIs/Data Structures

- `UnwindingInlineAsm { span }` reports unsupported unwinding from inline asm.
- `CopyBitcode { err }` reports failures copying bitcode into object files.
- `LtoBitcodeFromRlib { gcc_err }` reports failures extracting LTO bitcode from rlibs.
- `ExplicitTailCallsUnsupported` reports unsupported `become` explicit tail calls.
- `NulBytesInAsm { span }` reports inline asm strings containing NUL bytes.
- All diagnostics derive `rustc_macros::Diagnostic`.

## Control Flow

This file has no executable control flow. Other backend modules instantiate these structs and pass them to rustc's diagnostic context. For example, `builder.rs` emits `ExplicitTailCallsUnsupported` from `tail_call`.

## Dependencies

- `rustc_macros::Diagnostic` supplies diagnostic derive behavior.
- `rustc_span::Span` supplies primary spans for span-attached diagnostics.
- Backend call sites in builder, asm, and LTO/write paths depend on these types.

## Integration Points

- `builder.rs` integrates with `ExplicitTailCallsUnsupported`.
- Inline asm lowering is expected to use `UnwindingInlineAsm` and `NulBytesInAsm`.
- Object/LTO backend code is expected to use `CopyBitcode` and `LtoBitcodeFromRlib`.

## Risks

- Diagnostics are only useful where call sites choose to emit them; unsupported paths that use `unimplemented!()` bypass these structured errors.
- Messages are concise and do not include remediation beyond the unsupported/failure condition.
- `CopyBitcode` embeds `std::io::Error`, so formatting quality depends on the underlying OS error.

## Test/Build Signals

- Compile tests should assert diagnostic text for explicit tail calls, asm unwinding, and NUL-containing asm.
- LTO/object tests should exercise error propagation from bitcode copy/extraction failures.
- Backend code review should prefer these diagnostics over new panics for user-triggerable unsupported features.
