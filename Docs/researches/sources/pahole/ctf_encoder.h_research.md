# Research: sources/pahole/ctf_encoder.h

## Purpose
`ctf_encoder.h` publishes the single CTF encoder entry point for converting a loaded compilation unit into CTF output.

## Important APIs/Data Structures
- Forward declaration: `struct cu`.
- Public function: `int cu__encode_ctf(struct cu *cu, int verbose)`.

## Control Flow
Callers pass a populated `struct cu` and a verbosity flag to `cu__encode_ctf`. The implementation in `ctf_encoder.c` performs all allocation, encoding, and cleanup internally, returning `0` on success or a negative/error status on failure.

## Dependencies
The header has no includes and depends only on callers having a compatible declaration of `struct cu` when they use the function.

## Integration Points
This header bridges generic pahole encoding paths to the CTF-specific implementation. It is the public counterpart to `ctf_encoder.c` and the producer-side counterpart to `ctf_loader.c`.

## Risks
The API does not expose configuration beyond `verbose`; all other behavior is implicit in the CU and global encoder state. Because no include guard dependencies are pulled in, callers must include the right project headers for `struct cu` definitions when needed.

## Test/Build Signals
Successful compilation of CTF-output code against this header and successful linking against `ctf_encoder.c` validate the declaration. Runtime validation is covered by invoking CTF output generation and reloading/diffing it.
