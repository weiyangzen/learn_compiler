# Research: sources/newlib-cygwin/newlib/libc/include/ar.h

## Purpose
This header defines the traditional Unix archive file format constants and header structure used by `ar` archives.

## Important APIs/data structures
It defines archive magic constants `ARMAG`, `SARMAG`, old magic values `OARMAG1`/`OARMAG2`, extended name prefix `AR_EFMT1`, member trailer `ARFMAG`, and `struct ar_hdr` with fixed-width textual metadata fields.

## Control flow
There is no runtime flow. Consumers parse archive bytes according to the fixed field sizes and constants.

## Dependencies
The file has no includes and uses only C character arrays and macros.

## Integration points
Archive tools, static library readers, and object-file utilities use this header to recognize and parse `.a` libraries.

## Risks
Fields are fixed-width ASCII representations, not native integers. Consumers must handle padding, extended names, and malformed archive headers carefully.

## Test/build signals
Tests should parse simple archives, extended-name archives, malformed magic strings, and member size/date fields near their width limits.
