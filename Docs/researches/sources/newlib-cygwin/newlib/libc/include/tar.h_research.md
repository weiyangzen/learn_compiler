# Research: sources/newlib-cygwin/newlib/libc/include/tar.h

## Purpose
This public POSIX header defines constants for ustar archive headers. It provides magic/version strings, typeflag values, and mode-bit constants used by tar readers and writers.

## Important APIs/Data Structures
Constants include `TMAGIC`, `TMAGLEN`, `TVERSION`, `TVERSLEN`, type flags such as `REGTYPE`, `LNKTYPE`, `SYMTYPE`, `DIRTYPE`, `FIFOTYPE`, and mode bits such as `TSUID`, `TSGID`, `TSVTX`, `TUREAD`, `TUWRITE`, `TUEXEC`, group bits, and other bits.

## Control Flow
There is no runtime control. `TSVTX` is feature-gated for XSI or older POSIX visibility.

## Dependencies
It includes `sys/features.h` for visibility decisions.

## Integration Points
Archive utilities and libraries use these constants when parsing or creating POSIX ustar headers. The values align with standard tar header field encodings rather than filesystem `stat` macros, though they are numerically related.

## Risks
These constants are byte-level archive format contracts; changing them breaks tar interoperability. Feature gating around `TSVTX` can affect strict standards builds.

## Test/Build Signals
Compile tests should verify constants under POSIX/XSI modes. Archive tests should create and read ustar entries for regular files, links, directories, devices, FIFOs, and mode bits.
