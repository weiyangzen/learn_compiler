# Research: sources/nasm/asm/floats.h

## Purpose
`floats.h` declares the floating-point constant conversion interface and the format metadata used by NASM's assembler.

## Important APIs/Data Structures
- `enum float_round` defines rounding controls: nearest, toward zero, down, and up.
- `struct ieee_format` describes a target float encoding with total bytes, mantissa bits, explicit integer-bit flag, exponent bits, and output offset.
- `extern const struct ieee_format fp_formats[FLOAT_ERR]` exposes the format table.
- `float_const()` encodes a string float constant into bytes.
- `float_deffmt()` maps a byte width to a default `enum floatize`.
- `float_option()` applies textual float options.

## Control Flow
The header has no runtime flow. It provides declarations for code that needs to convert parsed float constants or change float-conversion behavior.

## Dependencies
It includes `nasm.h` for `uint8_t`, `enum floatize`, and `FLOAT_ERR`. Consumers must use format enums and buffer sizes compatible with the table defined in `floats.c`.

## Integration Points
`eval.c` uses `fp_formats` and `float_const()` for floatize expression functions. Data-definition assembly uses the conversion API for floating data elements. `directiv.c` calls `float_option()` for `[FLOAT]` directives.

## Risks
`struct ieee_format` is tightly coupled to the implementation and `enum floatize` ordering. Callers must provide a `result` buffer large enough for the chosen format. `float_option()` changes global converter state rather than returning an independent configuration.

## Test/Build Signals
Compile checks should ensure `FLOAT_ERR` and `enum floatize` agree with the table definition. Behavioral tests should cover all byte widths accepted by `float_deffmt()` and option strings accepted or rejected by `float_option()`.
