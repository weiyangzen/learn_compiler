# Research: sources/uclibc-ng/ldso/ldso/arc/dl-syscalls.h

## Purpose
Acts as the ARC architecture placeholder for loader syscall customizations.

## Important APIs/Data Structures
No APIs or macros are defined directly in the visible file beyond comments.

## Control Flow
There is no active control flow; the file exists so generic `dl-syscall.h` can include an architecture-specific hook consistently.

## Dependencies
No includes or declarations are present.

## Integration Points
Included by common syscall wrapper code for ARC targets.

## Risks
If ARC needs syscall ABI fixes, they must be added here or common wrappers may be wrong. The file currently relies entirely on generic syscall machinery.

## Test/Build Signals
ARC loader builds and runtime filesystem mapping tests validate that no custom syscall glue is currently required.
