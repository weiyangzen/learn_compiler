# Research: sources/newlib-cygwin/newlib/libc/stdlib/seed48.c

## Purpose
Implements rand48 full-width seeding and returns the previous internal seed.

## Important APIs/Data Structures
Exports `_seed48_r(struct _reent *, unsigned short[3])` and public `seed48` unless `_REENT_ONLY`. Uses a static `unsigned short sseed[3]` as the returned old seed buffer.

## Control Flow
The function checks rand48 state, copies the current internal seed into `sseed`, replaces the internal seed from `xseed`, resets multiplier and addend to defaults, and returns `sseed`.

## Dependencies
Includes `rand48.h` for state macros and default constants.

## Integration Points
Affects internal-buffer rand48 functions such as `drand48`, `lrand48`, and `mrand48`, and resets shared rand48 parameters used by all family members.

## Risks
The returned pointer refers to a static buffer overwritten by later calls, so it is not thread-safe. It does not copy back into the caller's seed.

## Test/Build Signals
Tests should verify old-seed return, default multiplier/addend reset, and sequence changes after seeding. Threaded tests should not assume stable returned storage.
