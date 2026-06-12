# Research: sources/llvm-project/polly/lib/External/isl/imath/rsamath.h

## Purpose
`rsamath.h` declares a small RSA primitive API and PKCS#1 v1.5 encoding helpers built on imath integers.

## Important APIs and Data Structures
The header defines `random_f`, a callback type for filling nonzero random bytes. It declares integer/octet conversions, primitive RSA encrypt/decrypt/sign/verify transforms, maximum message-length calculation, and PKCS#1 v1.5 encode/decode helpers.

## Control Flow
The header itself has no runtime control flow. Comments specify input/output buffer ownership, message movement, tag handling, and error cases such as insufficient buffer room or invalid encoded form.

## Dependencies
It includes `imath.h` and uses `mp_int`/`mp_result`. C++ callers are supported with `extern "C"`.

## Integration Points
`rsamath.c` implements the declarations. External RSA demos or callers can use this as a low-level primitive layer after converting key components and messages to `mp_int`.

## Risks
The API is low-level and exposes raw RSA operations without padding policy enforcement beyond the helper functions. Callers are responsible for secure randomness, key validity, side-channel concerns, and correct tag use.

## Test and Build Signals
Compiling `rsamath.c` against this header validates signatures. Runtime tests should cover buffer size limits, tag mismatch, message range checks, and encode/decode round trips.
