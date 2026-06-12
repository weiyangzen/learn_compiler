# Research: sources/uclibc-ng/libc/misc/getloadavg/Makefile.in

## Purpose
`Makefile.in` adds the `getloadavg` implementation to libc unconditionally for this misc component.

## Important APIs/Data Structures
- `CSRC-y := getloadavg.c` names the single implementation source.
- `MISC_GETLOADAVG_*` variables derive source and object lists.
- `libc-y += $(MISC_GETLOADAVG_OBJ)` always contributes the object.
- `CLEAN_libc/misc/getloadavg` removes generated objects.

## Control Flow
The file registers `libc/misc/getloadavg`, maps `getloadavg.c` to an output object, appends it to `libc-y`, and defines a matching cleanup rule.

## Dependencies
- The listed `getloadavg.c` source.
- Top-level `libc-y` and object build rules.
- Output suffix conventions `o` and `os`.

## Integration Points
- Makes the sysinfo-backed `getloadavg` symbol part of ordinary libc builds.
- Provides a simple, non-optional misc API object for consumers expecting BSD/GNU-compatible load average queries.

## Risks
- Because the object is unconditional, any portability failure in `getloadavg.c` affects all builds that include this directory.
- If the source list gains wrappers, `CSRC-y` must be updated or symbols will be missing.
- The clean target only covers object suffixes named here.

## Test/Build Signals
- Successful builds should emit `libc/misc/getloadavg/getloadavg.o`.
- No feature symbol is required to include the object.
- Clean should remove `*.o` and `*.os` in the output directory.
