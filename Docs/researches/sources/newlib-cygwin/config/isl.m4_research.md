# Research: sources/newlib-cygwin/config/isl.m4

## Purpose

`isl.m4` configures detection of the Integer Set Library used by GCC Graphite optimizations. It parses user-supplied include/library locations, handles in-tree isl, checks minimum isl API availability, and provides failure hooks when Graphite was explicitly requested.

## Important APIs and Data Structures

- `ISL_INIT_FLAGS` defines `--with-isl-include`, `--with-isl-lib`, and `--disable-isl-version-check`, then initializes `islinc`, `isllibs`, and `ENABLE_ISL_CHECK`.
- `ISL_REQUESTED(ACTION-IF-REQUESTED, ACTION-IF-NOT)` distinguishes explicit isl requests from opportunistic detection.
- `ISL_CHECK_VERSION` links against isl and gmp to check for APIs from isl 0.14/0.15/0.16.
- `ISL_IF_FAILED(ACTION-IF-FAILED)` clears failed flags and runs an action if Graphite was requested but isl is unavailable.
- Important variables include `with_isl`, `with_isl_include`, `with_isl_lib`, `gcc_cv_isl`, `ac_has_isl_options_set_schedule_serialize_sccs`, and `islver`.

## Control Flow

Initialization first honors `--without-isl`, then builds `-I` and `-L` flags from a prefix or separate include/lib options. If no explicit flags are present but `${srcdir}/isl` exists, it selects the in-tree build paths and disables version checks because the library is not built yet. Version checking temporarily appends isl and gmp flags to `CFLAGS`, `LDFLAGS`, and `LIBS`, probes specific isl symbols, optionally substitutes `islver=0.15`, then restores the saved flags.

## Dependencies

The macros depend on isl headers such as `<isl/ctx.h>` and `<isl/schedule.h>`, libisl, gmp include/library flags (`gmpinc`, `gmplibs`), the libtool object directory variable `lt_cv_objdir`, and GCC configure variables around Graphite.

## Integration Points

Top-level GCC configure logic uses these macros to enable or disable Graphite support. The output flags feed later compiler and library link commands, while `ISL_IF_FAILED` lets configure produce a hard error only when the user explicitly requested isl/Graphite.

## Risks

In-tree isl disables version checks, so API mismatches are deferred to compile time. Link probes rely on both isl and gmp flags being correct; stale or partial `with_isl_*` values can produce confusing failures. The version message accepts deprecated 0.14 functionality but separately detects the newer scheduling API.

## Test and Build Signals

Configure should show the isl version checks unless in-tree isl disabled them. A working setup leaves non-empty `isllibs` and `islinc` and successfully compiles Graphite code that calls the probed isl APIs.
