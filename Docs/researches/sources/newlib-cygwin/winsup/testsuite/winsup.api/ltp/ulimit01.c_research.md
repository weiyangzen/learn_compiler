# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/ulimit01.c

## Purpose
`ulimit01.c` is a table-driven smoke and boundary test for `ulimit(2)`. It checks file-size limit queries and sets, including an expected failure for a negative `UL_SETFSIZE` value and conditional memory/descriptor limit queries when the platform defines them.

## Important APIs/Data Structures
The central structure is `struct limits_t`, containing command, new limit, a flag for deriving new limits from `UL_GETFSIZE`, and whether failure is expected. `Scenarios[]` includes `UL_GETFSIZE`, several `UL_SETFSIZE` cases, and optional `UL_GMEMLIM`, `UL_GDESLIM`, and `UL_GSHMEMLIM` cases. The primary API is `ulimit(cmd, limit)`.

## Control Flow
`main()` computes `TST_TOTAL` from `Scenarios[]`, parses options, calls `setup()`, and loops over scenarios. Each scenario invokes `TEST(ulimit(cmd, limit))`. Expected failures pass when the call returns `-1`; unexpected failures fail. After a successful `UL_GETFSIZE`, later scenario `newlimit` values are patched to the current limit and one less than current limit.

## Dependencies
The file depends on `<ulimit.h>`, platform definitions for `UL_*` constants, and the LTP harness. Conditional compilation depends on optional `UL_GMEMLIM`, `UL_GDESLIM`, and `UL_GSHMEMLIM` macros.

## Integration Points
`TCID = "ulimit01"` and dynamic `TST_TOTAL` make this an LTP suite member whose case count varies by platform. It is self-contained and creates no temp files.

## Risks
`ulimit()` is legacy and not uniformly supported across modern systems. The scenario mutation means ordering is semantically important: derived `UL_SETFSIZE` tests must follow `UL_GETFSIZE`. Format strings print `long limit` through `%d` in several messages.

## Test/Build Signals
Passing output reports expected return/failure per `ulimit()` scenario. Build requires the platform to expose `<ulimit.h>` and whichever `UL_*` constants survive preprocessing.
