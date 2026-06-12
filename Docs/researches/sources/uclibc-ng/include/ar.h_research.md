# Research: sources/uclibc-ng/include/ar.h

## Purpose
This header describes the traditional Unix `ar` archive file format.

## Important APIs/Data Structures
It defines `ARMAG`, `SARMAG`, `ARFMAG`, `and struct ar_hdr` with fixed-width ASCII fields for member name, timestamp, uid/gid, mode, size, and trailer magic.

## Control Flow
There is no runtime flow; the header supplies constants and a binary layout.

## Dependencies
It depends on `<sys/cdefs.h>` for declaration macros.

## Integration Points
Archive readers, linkers, or tooling can use this layout to parse static libraries and `ar` archives.

## Risks
All numeric fields are ASCII text, not native integers. Long filename variants are not modeled by additional structures here.

## Test/Build Signals
Compile users should see `SARMAG == 8` and `sizeof(struct ar_hdr)` matching the archive member header layout.
