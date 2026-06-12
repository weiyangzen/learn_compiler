# Research: sources/newlib-cygwin/include/fopen-vms.h

## Purpose
Defines portable `fopen` mode strings for VMS, where binary files require VMS-specific record format and record attribute options.

## Important APIs/Data Structures
Binary macros use strings such as `rb,rfm=udf,rat=none` and update/write/append equivalents. Text macros use normal C mode strings: `r`, `w`, `a`, `r+`, `w+`, and `a+`.

## Control Flow
The header is declarative. Host-dependent configuration chooses this file, and later file-opening code uses the macros without branching on VMS locally.

## Dependencies
No headers are included. The mode strings depend on the VMS C runtime accepting `rfm=udf` and `rat=none` qualifiers.

## Integration Points
Used by portability layers for tools that need exact binary I/O on VMS while sharing source with Unix and DOS-like hosts.

## Risks
Using these strings on non-VMS hosts can fail. Omitting the VMS qualifiers for binary files can change record handling and corrupt object/archive data.

## Test/Build Signals
Signals include VMS-host builds selecting this variant and binary file tests that verify unformatted records and no record attributes are used for binary streams.
