# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/tlibio.h

## Purpose
Defines synchronous/asynchronous I/O method bitmasks and libio helper prototypes for LTP tests.

## Important APIs/data structures
Defines `LIO_IO_*`, `LIO_WAIT_*`, `LIO_RANDOM`, `LIO_USE_SIGNAL`, `struct lio_info_type`, and prototypes such as `lio_parse_io_arg1`, `lio_parse_io_arg2`, `lio_write_buffer`, `lio_read_buffer`, and `lio_random_methods`.

## Control flow
Tests parse method strings into bitmasks, choose read/write strategies, and optionally wait with polling, pause, aio suspend, or platform-specific mechanisms.

## Dependencies
Implementation is outside the listed files; header has conditional sections for SGI, Linux, and CRAY.

## Integration points
Supports portable LTP I/O stress tests, subject to the platform macros available in the Cygwin build.

## Risks
Many combinations are platform-conditional and may be undefined on Cygwin; async signal waits are timing-sensitive.

## Test/build signals
Build signal is consumers compiling with expected platform macros; runtime signal is I/O tests using selected methods.
