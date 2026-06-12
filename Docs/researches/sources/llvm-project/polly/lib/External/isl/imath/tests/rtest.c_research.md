# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/rtest.c

## Purpose
`rtest.c` is a small RSA padding test driver. It creates a deterministic message, applies PKCS#1 v1.5 encoding with random nonzero padding, decodes the result, and prints all buffers in hexadecimal.

## Important APIs/Data Structures
The file uses `mp_result` and RSA helpers from `rsamath.h`: `rsa_pkcs1v15_encode()` and `rsa_pkcs1v15_decode()`. Local helpers are `random_fill()` for nonzero random bytes and `print_buf()` for formatted hex dumps.

## Control Flow
`main()` validates `<bufsize> <msglen>`, clamps message length to buffer length, allocates a zeroed buffer, fills the message with increasing byte values, prints it, encodes in-place, prints the encoded buffer, decodes in-place, and prints the decoded message. Non-OK RSA results terminate with an error message.

## Dependencies
The file depends on standard C headers for memory, strings, time, and I/O, plus `rsamath.h` for RSA/imath result types and functions. Randomness uses `srand(time(NULL))` and `rand()`.

## Integration Points
It exercises the RSA utility layer built on imath. The callback signature of `random_fill()` is the integration point passed into `rsa_pkcs1v15_encode()`.

## Risks
The randomness is not cryptographic and is appropriate only for testing. The test prints data but does not automatically compare the decoded message against the original buffer, so automated pass/fail depends mostly on return codes.

## Test/Build Signals
Build success requires `rsamath.h` and linked RSA math implementation. Runtime success exits zero after encode/decode and emits original, encoded, and decoded hex dumps.
