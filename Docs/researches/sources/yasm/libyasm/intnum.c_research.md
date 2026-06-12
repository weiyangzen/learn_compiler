# Research: sources/yasm/libyasm/intnum.c

## Purpose

`intnum.c` implements YASM's arbitrary-width integer value type for expression folding, literal parsing, range checking, sized serialization, LEB128 encoding/decoding, and debug/string output.

## Important APIs/Data Structures

- `struct yasm_intnum` stores either a native `long` (`INTNUM_L`) or a 256-bit BitVector (`INTNUM_BV`).
- Static BitVectors `conv_bv`, `result`, `spare`, `op1static`, and `op2static` are shared scratch state initialized at subsystem startup.
- `from_dec_data` stores BitVector decimal-parser state.
- Creation APIs parse decimal, binary, octal, hex, NASM/TASM character constants, unsigned/signed long values, LEB128, and sized little-endian buffers.
- Calculation supports arithmetic, bitwise, logical, comparison, shift, negation, and selected invalid expression operators.
- Serialization APIs write sized fields, LEB128 values, native signed/unsigned LEB128 helpers, decimal strings, and debug hex output.

## Control Flow

Initialization allocates all scratch BitVectors and decimal conversion data. Literal creation parses into `conv_bv` where needed, reports parse/overflow errors, then compresses into native-long storage when possible via `intnum_frombv()`. Native integers are converted back to BitVector form through `intnum_tobv()` when full-width operations are needed.

`yasm_intnum_calc()` converts operands to scratch BitVectors, validates operand presence, dispatches by expression operator, sets divide-by-zero or invalid-operation errors when needed, and compresses the result back into the accumulator. Shift-right preserves the sign bit, so it behaves as an arithmetic shift for negative values.

`yasm_intnum_get_sized()` reads the destination buffer into a BitVector, checks fit/truncation warnings, applies right shift if requested, copies the requested value bit range into the destination at `shift`, and writes bytes back. `yasm_intnum_check_size()` and `yasm_intnum_in_range()` provide fit/range predicates for encoders.

LEB128 decoding reads 7-bit chunks, sign-extends signed values, and reports byte count. LEB128 encoding computes the required bit length, emits continuation bytes, and has convenience wrappers for native signed/unsigned long values.

## Dependencies

- `bitvect.h` is the core arithmetic and conversion backend.
- `file.h` supplies endian-oriented buffer helpers and related types.
- `errwarn.h` supplies literal, overflow, arithmetic, divide-by-zero, truncation, and invalid-operation diagnostics.
- `coretype.h` provides `yasm_expr_op` and opaque declarations.

## Integration Points

`expr.c` relies on intnum operations for constant folding and identity checks. Object/data output uses sized serialization and LEB128 helpers. Parsers use literal constructors for numeric tokens and character constants. Encoders call range and size checks before selecting instruction encodings.

## Risks

- Static scratch BitVectors make the implementation non-reentrant and not thread-safe.
- The native width is fixed at 256 bits; larger literals set overflow diagnostics but still proceed through conversion state.
- Big-endian sized input/output paths are explicitly unimplemented and call internal error.
- Several functions saturate or truncate (`get_uint`, `get_int`, sized output), so callers must check size separately when exactness matters.
- Unsigned division/modulo comments note TODOs about operand signedness; signed division currently uses the same BitVector divide path.
- `yasm_intnum_is_zero/pos1/neg1` only return true for native-long storage, not arbitrary BitVector values with the same numeric value.

## Test/Build Signals

Direct signals include `leb128_test.c` and assembler tests for wide identities, shifts, masks, character constants, unary operations, and value range warnings. Build must ensure `yasm_intnum_initialize()` runs before literal parsing and cleanup runs after all intnums are destroyed.
