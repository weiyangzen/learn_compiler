# Research: sources/newlib-cygwin/libgloss/wince/acinclude.m4

## Purpose

This configure snippet selects extra WinCE socket libraries for specific targets.

## Important APIs/Data Structures

- Shell variable: `WINCE_STUB_LIBS`.
- Case match: `*arm*-wince-pe` sets `-lsslsock`.
- Exports the value with `AC_SUBST(WINCE_STUB_LIBS)`.

## Control Flow

Configure initializes the variable empty, matches the target triplet, optionally assigns the SSL socket library, and substitutes it into generated makefiles.

## Dependencies

It depends on autoconf shell processing and the `target` configure variable.

## Integration Points

`Makefile.inc` consumes `$(WINCE_STUB_LIBS)` when linking `%D%/stub.exe`.

## Risks

Only the ARM WinCE PE pattern receives the extra library; other WinCE variants may need additional cases if their socket stack differs.

## Test/Build Signals

Configure output should show `WINCE_STUB_LIBS` substituted. A target build should link the stub with `-lsslsock` for ARM WinCE PE.
