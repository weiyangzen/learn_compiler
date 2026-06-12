# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/value.rs

## Purpose

`value.rs` defines `Scalar`, the immediate primitive value representation used by MIR interpretation. A scalar is either raw initialized bytes (`ScalarInt`) or a pointer with provenance and target pointer size. The file provides constructors and typed extraction helpers for integers, floats, booleans, chars, and pointers.

## Important APIs and Data Structures

- `Scalar<Prov = CtfeProvenance>` has `Int(ScalarInt)` and `Ptr(Pointer<Prov>, u8)` variants.
- Constructors include `from_pointer`, `from_maybe_pointer`, `null_ptr`, integer and float constructors, `from_bool`, `from_char`, and target `usize`/`isize` constructors.
- `to_bits_or_ptr_internal` exposes low-level scalar contents while enforcing requested size.
- `to_pointer` converts pointer-sized integers into no-provenance pointers and provenanced scalars into `Pointer<Option<Prov>>`.
- `try_to_scalar_int`, `to_scalar_int`, and `clear_provenance` handle pointer-to-integer conversion according to provenance rules.
- Typed readers include `to_bool`, `to_char`, `to_uint`, `to_int`, fixed-width integer readers, target-size readers, and float readers.

## Control Flow

Creation paths wrap primitives as `ScalarInt` or store a pointer plus target pointer-size byte count. Maybe-provenance pointers become either a true pointer scalar or an integer address scalar. Extraction first checks that the scalar is not zero-sized and that requested sizes match. Integer extraction rejects non-address provenance by returning or throwing an unsupported pointer-as-int error; if the provenance offset is a real address, it can strip provenance into `ScalarInt`.

Semantic conversions add validation on top of bit extraction: booleans must be 0 or 1, chars must be valid Unicode scalar values, signed integers are sign-extended from the requested size, and floats are reconstructed from exact-width bits.

## Dependencies

The file depends on `rustc_abi::{HasDataLayout, Size}`, `rustc_apfloat` float types, `either`, `ScalarInt`, and interpret types/macros from the parent module: `Pointer`, `Provenance`, `CtfeProvenance`, `AllocId`, `PointerArithmetic`, `InterpResult`, `ScalarSizeMismatch`, and `interp_ok`.

## Integration Points

`Scalar` is re-exported by `mir::interpret::mod.rs` and used by constants, allocation reading/writing, diagnostics, and pretty-printing. `error.rs` embeds scalar values in UB diagnostics such as invalid enum tags. Pointer behavior is delegated to `pointer.rs`, while size and pointer-width decisions come from the active data layout.

## Risks

The enum variants are public for Rust ergonomics but documented as not for direct matching; callers should use conversion methods to preserve pointer provenance rules. Size mismatches intentionally become UB in interpreter contexts because shims can be declared with wrong ABI types. `clear_provenance` only works when pointer-to-int conversion is supported by the provenance model. Boolean and char validation must remain strict because these values are Rust validity invariants.

## Test and Build Signals

Signals include passing interpreter tests for scalar conversions, invalid bool/char UB, scalar size mismatch handling, pointer-to-int support and rejection, and float bit round trips. The 64-bit `Scalar` size assertion should remain stable for performance-sensitive interpreter state.
