# Research: sources/newlib-cygwin/libgloss/nds32/_link.S

## Purpose
This NDS32 `_link` is a deliberate failure stub for an unsupported POSIX operation.

## Important APIs/Data Structures
Important symbols: `_link`. Macros/constants: none visible in this file. Weak symbols: none visible in this file.

## Control Flow
It stores `EMLINK` through `_impure_ptr`, returns `-1` in `$r0`, and does not call the monitor.

## Dependencies
It depends on `_impure_ptr` and the NDS32 ABI for return values.

## Integration Points
It lets Newlib link while honestly reporting that the operation is not available on the minimal runtime.

## Risks
Applications expecting real process signaling or filesystem links must provide another implementation.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
