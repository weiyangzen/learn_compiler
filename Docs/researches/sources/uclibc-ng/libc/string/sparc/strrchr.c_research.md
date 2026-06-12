# Research: sources/uclibc-ng/libc/string/sparc/strrchr.c

## Purpose
Acts as a placeholder documenting that `strrchr` is implemented in `strchr.S` for the SPARC string implementation.

## Important APIs/Data Structures
No C function is defined here. The entire source content is the comment: `/* strrchr is in strchr.S */`.

## Control Flow
There is no runtime control flow. Build control flow relies on the parent make logic selecting the assembly source that contains the real symbol.

## Dependencies
Depends on the paired SPARC assembly file named in the comment and on the common build rules not treating this placeholder as a missing implementation.

## Integration Points
The placeholder keeps the source tree's expected libc string file layout while avoiding duplicate definitions of symbols implemented in SPARC assembly.

## Risks
The main risk is build-system drift: if the assembly file stops defining the documented symbol, this placeholder will not provide a fallback.

## Test/Build Signals
A SPARC build should resolve the documented symbol from the assembly object. Link failures or duplicate symbol errors indicate integration problems.
