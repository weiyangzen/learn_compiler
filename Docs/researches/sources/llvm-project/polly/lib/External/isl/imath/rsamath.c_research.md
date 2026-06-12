# Research: sources/llvm-project/polly/lib/External/isl/imath/rsamath.c

## Purpose
`rsamath.c` implements a small subset of PKCS#1 RSA primitives and PKCS#1 v1.5-style block encoding/decoding using imath integers.

## Important APIs and Data Structures
Public APIs include `rsa_i2osp`, `rsa_os2ip`, `rsa_rsaep`, `rsa_rsadp`, `rsa_rsasp`, `rsa_rsavp`, `rsa_max_message_len`, `rsa_pkcs1v15_encode`, and `rsa_pkcs1v15_decode`. The private `s_rsa_transform` performs the shared RSA modular exponentiation after range checking.

## Control Flow
`rsa_i2osp` zero-fills an output buffer, converts an integer to binary, and right-aligns it in the requested length. `rsa_os2ip` reads a binary buffer into an integer. The encrypt/decrypt/sign/verify primitives all call `s_rsa_transform`, which checks `0 <= msg < mod` and then calls `mp_int_exptmod`. Encoding moves the message to the end of the buffer, writes `0x00 || tag`, fills padding via a caller-provided nonzero-byte filler, and inserts a zero separator. Decoding validates the prefix, scans to the separator, moves message bytes to the front, and clears the tail.

## Dependencies
It includes `rsamath.h`, `<limits.h>`, and `<string.h>`. Integer operations come from `imath.c`.

## Integration Points
The header makes these primitives available to RSA examples or external callers. `examples/rsakey.c` does not include this file, but generated keys from that example can conceptually feed these operations.

## Risks
The `rsa_i2osp` length comparison appears inverted relative to typical I2OSP semantics and should be tested carefully. `rsa_pkcs1v15_decode` scans for a zero separator without an explicit bound inside the loop beyond the initial prefix check, so malformed buffers without a separator can overrun. Padding validation assumes the filler produces nonzero bytes and does not check the minimum eight padding bytes on decode. None of these operations are constant-time.

## Test and Build Signals
No listed dedicated RSA test exists. Build requires `imath.c`. Practical validation should include I2OSP/OS2IP round trips, transform range checks, and malformed PKCS#1 v1.5 decode cases.
