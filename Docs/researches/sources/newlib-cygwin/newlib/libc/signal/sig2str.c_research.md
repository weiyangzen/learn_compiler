# Research: sources/newlib-cygwin/newlib/libc/signal/sig2str.c

## Purpose
Implements Issue 8-style conversion between signal numbers and symbolic signal names.

## Important APIs/Data Structures
`sig2str`, `str2sig`, `sig_name_and_num`, `sig_array`, `SIG2STR_MAX`, and real-time signal parsing using `SIGRTMIN`/`SIGRTMAX` when available.

## Control Flow
`sig2str` searches the static signal table and handles real-time signal offsets. `str2sig` accepts names, numeric strings, and real-time forms, validates ranges, and stores the resulting signal number.

## Dependencies
`signal.h`, `string.h`, `stdio.h`, `stdlib.h`, and target-defined signal macros.

## Integration Points
Used by applications needing portable signal-name conversion and built as part of newlib signal support.

## Risks
The supported table depends on target macros, so behavior varies by platform. Real-time signal parsing is range-sensitive and must fit `SIG2STR_MAX` output constraints.

## Test/Build Signals
Tests should cover every signal macro present on a target, numeric strings, invalid names, `RTMIN`/`RTMAX` forms, and output buffer sizing.
