# Research: sources/yasm/libyasm/floatnum.c

## Purpose

`floatnum.c` implements YASM's internal floating-point number type, decimal parsing, negation, conversion to IEEE-like 16/32/64/80-bit encodings, overflow/underflow warning generation, and debug printing.

## Important APIs/Data Structures

- `struct yasm_floatnum` stores an 80-bit explicit mantissa `wordptr`, biased exponent, sign byte, and flags.
- Internal constants define the 97-bit working format, exponent bias/ranges, mantissa size, and zero flag.
- `POT_Entry` and `POT_Entry_Source` represent powers-of-ten tables used to scale decimal input efficiently.
- `POT_TableN` and `POT_TableP` are runtime-allocated lookup tables initialized by `yasm_floatnum_initialize()` and freed by cleanup.
- Public APIs create/copy/destroy floatnums, perform supported arithmetic, convert to integer or sized byte buffers, validate output sizes, and print diagnostic representations.

## Control Flow

Initialization builds positive and negative powers-of-ten tables from static byte sources, with `POT_TableP` intentionally pointer-offset so index `-1` is available. Creation parses sign, significant digits, decimal point, and exponent from a C-format decimal string. It accumulates significant digits into the mantissa with BitVector operations, normalizes, scales by powers of ten using repeated `floatnum_mul()`, then rounds when the result is finite and nonzero.

Conversion to output formats goes through `floatnum_get_common()`: copy and round mantissa bits into an output BitVector, adjust the exponent bias, detect underflow/overflow, set exponent/sign fields, read little-endian bytes, and return status. `yasm_floatnum_get_sized()` dispatches to half, single, double, or extended formats and optionally emits standard warnings.

Only unary negation is supported by `yasm_floatnum_calc()`; other operations set a floating-point error.

## Dependencies

- `bitvect.h` provides all arbitrary-width mantissa and output-bit manipulation.
- `file.h` supplies endian load macros for `yasm_floatnum_get_int()`.
- `errwarn.h` supplies unsupported-operation errors and overflow/underflow warnings.
- `coretype.h` supplies the opaque type declarations and `yasm_expr_op` enum.

## Integration Points

`expr.c` stores floatnum leaves and invokes `yasm_floatnum_calc()` for unary negation during simplification. Object/data emission code uses sized conversion to encode floating constants. Test code can call print/conversion APIs directly.

## Risks

- Initialization and cleanup manage global tables and must be paired; the pointer offset on `POT_TableP` is easy to mishandle.
- The code explicitly rejects shifts, big-endian output, and mismatched destination/value sizes by internal error.
- Only negation arithmetic is implemented, so expression folding of binary float operations is unsupported.
- Static global tables and BitVector allocation make the implementation non-thread-local.
- Decimal parsing assumes a valid C-style numeric string from the caller and uses `sscanf()` for exponent parsing.

## Test/Build Signals

`sources/yasm/libyasm/tests/floatnum_test.c` is the direct test signal. Additional signals are assembler tests involving floating constants and warnings for overflow or underflow. Build must link BitVector support and call `yasm_floatnum_initialize()` before parsing float literals.
