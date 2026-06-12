# Research: sources/yasm/libyasm/intnum.h

## Purpose

`intnum.h` declares the integer-number interface used throughout libyasm for numeric literals, expression arithmetic, range checks, endian-sized output, LEB128 encoding, string conversion, and debugging.

## Important APIs/Data Structures

- `yasm_intnum` is opaque; its native-versus-BitVector representation is hidden.
- Lifecycle APIs initialize/cleanup global support state and create/copy/destroy values.
- Constructors support decimal, binary, octal, hex, NASM/TASM character constants, native signed/unsigned longs, LEB128 buffers, and sized byte buffers.
- Arithmetic API `yasm_intnum_calc()` accepts `yasm_expr_op`.
- Predicate/query APIs include compare, zero/setters, simple identity checks, sign, native signed/unsigned extraction, fit checks, and range checks.
- Output APIs include sized field write, intnum/native LEB128 output and size calculation, decimal string extraction, and debug printing.

## Control Flow

Consumers initialize the intnum subsystem, create values from parser tokens or buffers, fold expressions with `yasm_intnum_calc()`, query fit/range for encoders, serialize to destination buffers or LEB128, and destroy values when expression/value ownership ends. The size-check API separates exactness validation from truncating output APIs.

## Dependencies

The header requires `yasm_intnum`, `yasm_expr_op`, `size_t`, `FILE`, and export decoration to be available. Implementation dependencies such as BitVector are intentionally hidden.

## Integration Points

Expression simplification, value encoding, object writers, parsers, and tests all use this API. `expr.c` owns intnum leaves, calls `yasm_intnum_calc()` for folding, and uses identity predicates to simplify algebraic forms.

## Risks

- The API exposes many operations that may set global diagnostic state rather than returning detailed status.
- `yasm_intnum_get_uint()` and `yasm_intnum_get_int()` are truncating/saturating conveniences; callers needing correctness must use `yasm_intnum_check_size()`.
- `yasm_intnum_get_sized()` can warn for signed/unsigned ranges, but caller-provided `warn` sign convention must be correct.
- LEB128 functions write to caller-provided buffers and require sufficient space.

## Test/Build Signals

Tests should cover every literal base, character constant endian rule, arithmetic operator, boundary range, sized output with shifts, signed/unsigned LEB128, and string/debug output. Build signals include all users agreeing on `yasm_expr_op` and initialization ordering.
