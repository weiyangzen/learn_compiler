# Research: sources/rustc_codegen_gcc/src/errors.rs

## Purpose

`errors.rs` defines diagnostic structs used by the GCC backend for unsupported features and backend file/LTO failures.

## Important APIs/Data Structures

- `UnwindingInlineAsm` reports inline assembly that may unwind.
- `CopyBitcode` reports failures while copying emitted bitcode to an object path.
- `LtoBitcodeFromRlib` reports failures extracting or writing LTO object data from rlibs.
- `ExplicitTailCallsUnsupported` reports unsupported `become` explicit tail calls.
- `NulBytesInAsm` reports inline assembly containing NUL bytes.

## Control Flow

The file contains only diagnostic definitions. Callers instantiate these structs and emit them through rustc's diagnostic context.

## Dependencies

The diagnostics depend on `rustc_macros::Diagnostic`, `rustc_span::Span`, and standard `std::io::Error` for copy failures.

## Integration Points

`builder.rs` emits `ExplicitTailCallsUnsupported` in `tail_call()`. `back/write.rs` emits `CopyBitcode` on bitcode copy failure. `back/lto.rs` emits `LtoBitcodeFromRlib` when rlib object extraction cannot be written. Inline assembly lowering elsewhere in the backend uses the asm diagnostics.

## Risks

Diagnostics are only as precise as their callers' spans and error payloads. Some messages describe unsupported backend features, so adding support requires updating both call sites and expected UI output.

## Test/Build Signals

Signals include UI tests for explicit tail calls, inline asm unwind/NUL-byte errors, failed bitcode copy paths, and LTO extraction failures from corrupt or unwritable rlib inputs.
