# Research: sources/uclibc-ng/libc/pwd_grp/sgetspent.c

## Purpose

`sources/uclibc-ng/libc/pwd_grp/sgetspent.c` instantiates the non-reentrant `sgetspent` API by defining `GETXXKEY_*` macros and including `pwd_grp.c`, which in turn includes `pwd_grp_internal.c` for the generated wrapper.

## Important APIs and Data Structures

The generated API is `sgetspent. Important macro data includes GETXXKEY_FUNC=sgetspent`, `the entity type (struct passwd`, `struct group`, `or struct spwd)`, `the static buffer size`, `and any extra parameters passed through to the matching _r` function.

## Control Flow

Compilation expands the template into a function with static result storage and a lazily allocated buffer. At runtime the wrapper delegates to the corresponding reentrant function, then returns either the static result pointer or `NULL`.

## Dependencies

Dependencies include the reentrant lookup generated from `pwd_grp_internal.c`, parser helpers from `pwd_grp.c`, feature-test macros for some SVID/GNU functions, and the relevant system database path.

## Integration Points

This file exposes the traditional non-reentrant libc lookup API while sharing all scanner and parser behavior with the reentrant family.

## Risks

Risks include static storage lifetime, lack of thread isolation in returned data, and macro mistakes that connect a wrapper to the wrong reentrant parameter list or buffer size.

## Test and Build Signals

Build signals are feature-macro builds that either include or exclude the symbol as intended. Test signals should include repeated calls, not-found results, long records, and comparison with the corresponding `_r` function.
