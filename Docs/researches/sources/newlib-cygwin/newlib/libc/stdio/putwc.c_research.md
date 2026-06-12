# Research: sources/newlib-cygwin/newlib/libc/stdio/putwc.c

## Purpose
Implements locked wide-character output to a specified stream.

## Important APIs/Data Structures
`_putwc_r` and `putwc`; delegates to `_fputwc_r`/`fputwc`.

## Control Flow
The reentrant wrapper passes the wide character and stream to `_fputwc_r`; the public function calls `fputwc`.

## Dependencies
Depends on wide-character stdio support and `local.h`.

## Integration Points
Connects putwc API to the shared wide-output implementation.

## Risks
Wide orientation and multibyte conversion errors are handled below; this wrapper must not bypass them.

## Test/Build Signals
Runtime signals include successful wide output, orientation behavior, and encoding failure propagation.

Additional research note: The implementation deliberately avoids duplicating wide-output logic; it preserves one canonical path for conversion, orientation, buffering, and error handling in `fputwc`/`_fputwc_r`. This reduces wrapper risk but makes ABI coverage important so both public and reentrant names remain present.
