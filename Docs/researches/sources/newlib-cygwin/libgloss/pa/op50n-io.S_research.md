# Research: sources/newlib-cygwin/libgloss/pa/op50n-io.S

## Purpose
Implements low-level OP50N monitor I/O entry points for PA libgloss, including byte input/output and read/write style monitor calls.

## Important APIs/Data Structures
The important constants are monitor vector addresses such as `mon_start`, `where_ci`, `where_co`, `where_read`, and `where_write`. Exported routines are PA assembly entry points consumed as console and file I/O primitives.

## Control Flow
Each wrapper loads the configured monitor vector address, marshals arguments according to the OP50N monitor convention, branches into monitor code, and returns the monitor result to the caller.

## Dependencies
Depends on OP50N firmware at `0xd0000000`, PA calling conventions, and common libgloss higher-level functions such as `print`, `read`, and `write`.

## Integration Points
Archived into `libop50n.a` alongside common PA libgloss objects and `op50nled.o`.

## Risks
The hard-coded monitor vector table is board-specific; wrong ROM layout or calling convention will hang or jump to invalid code. It is also unsuitable for W89K despite sharing other PA objects.

## Test/Build Signals
Successful `op50n-io.o` assembly, `libop50n.a` creation, and OP50N test output through monitor console calls are the useful signals.
