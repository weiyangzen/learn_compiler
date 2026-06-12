# Research: sources/newlib-cygwin/libgloss/nios2/nios2-semi.txt

## Purpose
Documents the Nios II semihosting protocol implemented by the hosted I/O sources.

## Important APIs/Data Structures
Defines request codes `HOSTED_EXIT` through `HOSTED_SYSTEM`, the `break 1` trap convention, `r4` request code, `r5` parameter/immediate convention, and per-request parameter block layouts.

## Control Flow
The runtime issues `break 1`; the debug agent decodes `r4` and `r5`, performs the matching GDB File-I/O operation, writes return and errno fields back into the parameter block, and resumes execution except for exit.

## Dependencies
Depends on the Nios II ABI, the GDB remote File-I/O protocol, and the constants mirrored in `io.h`.

## Integration Points
Serves as the authoritative local reference for `io-nios2.S`, `io.h`, and every Nios II hosted wrapper.

## Risks
Documentation and implementation must stay synchronized. Exit is special because `r5` is an immediate code rather than a parameter-buffer pointer.

## Test/Build Signals
Build checks cannot validate this text directly; protocol conformance tests should exercise each documented request and confirm returned parameter words match the described layout.
