# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/rounding.c

## Purpose
`rounding.c` demonstrates imath rational decimal conversion with configurable rounding mode, precision, radix, and input value.

## Important APIs/data structures
It uses `mpq_t`, `mp_result`, `mp_size`, `mp_rat_init`, `mp_rat_read_decimal`, `mp_rat_decimal_len`, `mp_rat_to_decimal`, `mp_error_string`, and `mp_rat_clear`.

## Control flow
The program expects four arguments, initializes a rational, parses mode/precision/radix with `atoi`, prints selected settings, reads the rational decimal input, allocates the required decimal output buffer, converts with the chosen rounding mode and precision, prints the result, frees the buffer, clears the rational, and returns the imath result code.

## Dependencies
It depends on standard C allocation/I/O and imath integer/rational headers.

## Integration points
Built as an imath example and included in upstream standalone example coverage.

## Risks
The file notes that rounding mode must be specified by numeric value, not name. It does not validate `malloc` before use. `atoi` accepts malformed numeric arguments as zero, which may not be intended.

## Test/build signals
Tests should cover several rounding modes, precisions, radices, invalid rational input, and edge cases around exact and halfway values. Build validates decimal rational conversion APIs.
