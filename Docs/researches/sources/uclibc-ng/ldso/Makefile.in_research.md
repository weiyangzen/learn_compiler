# Research: sources/uclibc-ng/ldso/Makefile.in

## Purpose
Aggregates the dynamic loader and libdl build fragments for the ldso subtree.

## Important APIs/Data Structures
No variables are declared directly beyond included make fragments. The included files define loader and libdl objects, flags, targets, and cleanup rules.

## Control Flow
Make evaluation includes `$(top_srcdir)ldso/ldso/Makefile.in` followed by `$(top_srcdir)ldso/libdl/Makefile.in`.

## Dependencies
Depends on `top_srcdir` being set by the including makefile and on the two subordinate Makefile.in files.

## Integration Points
This is the composition point that brings both runtime dynamic loader and user-facing dynamic-loading library into the same build pass.

## Risks
Include order can matter if later fragments extend variables from earlier ones. Missing `top_srcdir` or removed subfragments will fail make parsing.

## Test/Build Signals
A make dry-run or normal ldso build should show rules for both the loader shared object and libdl artifacts.
