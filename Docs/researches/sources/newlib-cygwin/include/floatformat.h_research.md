# Research: sources/newlib-cygwin/include/floatformat.h

## Purpose
Declares GDB’s target-independent floating-point format descriptions and conversion helpers. It lets debugger code convert raw target floating-point bytes into host `double` values and back.

## Important APIs/Data Structures
`enum floatformat_byteorders` models little, big, little-byte/big-word, and VAX byte order. `enum floatformat_intbit` records explicit vs implicit integer bits. `struct floatformat` describes byte order, bit layout, exponent bias/NaN value, mantissa, name, validator, and optional split-half format. Extern formats cover IEEE half/single/double, ARM mixed-endian double/extended, VAX F/D/G, i387/m68k/i960/m88k extendeds, IA-64 spill/quad, and IBM long double. Functions are `floatformat_to_double`, `floatformat_from_double`, and `floatformat_is_valid`.

## Control Flow
Consumers select a `floatformat` for a target type, validate raw bytes, then convert to or from a host `double`.

## Dependencies
Includes `ansidecl.h` and uses plain C types with C++ linkage guards.

## Integration Points
Used by GDB register/memory value printing, target ABI descriptions, simulator/debugger conversions, and tests for non-host floating formats.

## Risks
Host `double` cannot represent every target format exactly, especially extended and split long double formats. Incorrect bit numbering, byte order, or NaN validation leads to misleading debugger output.

## Test/Build Signals
Signals include conversion roundtrip tests, byte-order fixtures, NaN/invalid encoding validation, and target register display tests for VAX, ARM mixed-endian, x87, IA-64, and IBM long double formats.
