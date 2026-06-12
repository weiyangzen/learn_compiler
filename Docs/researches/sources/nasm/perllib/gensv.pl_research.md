# Research: sources/nasm/perllib/gensv.pl

## Purpose
`gensv.pl` generates a deterministic-format Perl array of random 64-bit rotation vectors from `/dev/urandom`. The output is intended to be checked in or consumed by Perl tooling as `@random_sv_vectors`.

## Important APIs/Data Structures
The script uses command-line argument `$n`, `sysopen`, `sysread`, `unpack("V*", ...)`, `sprintf`, and line-wrapping state `$outl`/`$maxlen`. The generated data structure is a Perl array whose elements are two 32-bit little-endian words formatted as hexadecimal pairs.

## Control Flow
The script opens `/dev/urandom`, prints the array prologue, loops `$n` times reading exactly 8 bytes, unpacks them into two little-endian integers, formats one vector, wraps output lines when they exceed 78 characters, closes the device, and prints the Perl module terminator `1;`.

## Dependencies
It depends on Perl, `/dev/urandom`, and the `O_RDONLY` constant being available in the runtime environment. It writes to stdout only.

## Integration Points
Generated output can be redirected to a Perl include file used by NASM Perl utilities or tests that need stable random shift/vector data after generation.

## Risks
The script has no explicit `use Fcntl`, so portability depends on the Perl environment providing `O_RDONLY` as expected. It dies on short reads and requires Unix-like `/dev/urandom`. Re-running changes generated vectors, so outputs should be intentionally regenerated.

## Test/Build Signals
Signals include running `perl gensv.pl N`, seeing exactly `N` vector entries, valid Perl syntax ending in `1;`, and successful loading of the generated file by downstream Perl code.
