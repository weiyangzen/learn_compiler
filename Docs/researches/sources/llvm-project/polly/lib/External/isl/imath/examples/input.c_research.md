# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/input.c

## Purpose
`input.c` is a basic imath rational I/O demonstration that reads a value and prints it in a requested output radix.

## Important APIs/data structures
It uses `mpq_t`, `mp_size`, `mp_result`, `mp_rat_init`, `mp_rat_read_ustring`, `mp_rat_is_integer`, `mp_int_string_len`, `mp_rat_string_len`, `mp_int_to_string`, `mp_rat_to_string`, and `mp_rat_clear`.

## Control flow
The program reads a value argument and optional output radix, validates radix range, initializes a rational, parses the input with autodetected radix, allocates an output buffer sized for integer or rational representation, converts and prints the value, frees the buffer, and clears the rational.

## Dependencies
It depends on standard C allocation/I/O and `imrat.h`.

## Integration points
Built by imath example targets. It is a small standalone API sample, not part of Polly runtime behavior.

## Risks
The optional radix uses `atoi`, so malformed strings can become zero or an unintended radix. Error handling around `malloc` for `obuf` is absent before conversion. One diagnostic contains a spelling typo, which only affects user output.

## Test/build signals
Run with integer and rational inputs, autodetected prefixes, different radices, invalid values, and invalid output radix. Build validates rational I/O API compatibility.
