# Research: sources/newlib-cygwin/include/sha1.h

## Purpose
Declares a SHA-1 hashing API and context layout compatible with GNU utility code. It supports incremental hashing, block processing, stream hashing, and one-shot buffer hashing.

## Important APIs/Data Structures
`struct sha1_ctx` stores five hash words, total byte counters, buffer length, and a 128-byte internal buffer. APIs are `sha1_init_ctx`, `sha1_process_block`, `sha1_process_bytes`, `sha1_finish_ctx`, `sha1_read_ctx`, `sha1_stream`, and `sha1_buffer`.

## Control Flow
Clients initialize a context, feed aligned full blocks or arbitrary bytes, then finish or read the digest. Convenience functions wrap stream or memory-buffer processing.

## Dependencies
Uses integer typedefs selected from system availability and `FILE` for stream hashing. The implementation must supply endian-correct block transformation.

## Integration Points
Used wherever deterministic SHA-1 digests are needed for object metadata, checksums, or tests. The API mirrors GNU libc-style digest helpers.

## Risks
SHA-1 is cryptographically weak for collision resistance and should not be used for security-sensitive integrity. The context struct is public, so ABI layout changes are breaking. Callers must provide a result buffer of the expected digest size.

## Test/Build Signals
Known-answer SHA-1 vectors, streaming chunk-boundary tests, large-length counter tests, and endian cross-builds are the main validation signals.
