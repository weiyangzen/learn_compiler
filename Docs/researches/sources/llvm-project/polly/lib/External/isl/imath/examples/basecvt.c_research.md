# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/basecvt.c

## Purpose
`basecvt.c` is an imath example program that converts integer or rational values from one radix to another.

## Important APIs/data structures
It uses `mpq_t`, `mp_size`, `mp_result`, `mp_rat_init`, `mp_rat_read_ustring`, `mp_rat_is_integer`, `mp_int_string_len`, `mp_rat_string_len`, `mp_int_to_string`, `mp_rat_to_string`, and `mp_rat_clear`.

## Control flow
The program expects input radix, output radix, and one or more values. It validates radix ranges, initializes a rational value, loops over each argument, parses it in the input radix, reports invalid suffixes, allocates a correctly sized output buffer based on integer vs rational status, converts to the output radix, prints the result, and clears the rational state.

## Dependencies
It depends on standard C I/O/allocation and imath integer/rational headers.

## Integration points
The imath Makefile builds this under the `examples` target. Within Polly it is mirrored as an upstream example, not used by Polly codegen.

## Risks
Input radices are parsed with `atoi`, so malformed radix strings become zero. Buffer allocation depends on imath length functions. The program continues after some per-value parse errors but exits nonzero only if final `res` is not `MP_OK`.

## Test/build signals
Run examples converting known integers and rationals across bases, including invalid digits and min/max radix boundaries. Successful compilation with `imath.o` and `imrat.o` validates example API compatibility.
