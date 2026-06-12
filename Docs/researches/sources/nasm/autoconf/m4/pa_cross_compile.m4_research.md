# Research: sources/nasm/autoconf/m4/pa_cross_compile.m4

## Purpose
Initializes canonical build/host detection while preventing Wine from making cross-compiled Windows probes appear runnable.

## Important APIs/data structures
Defines `PA_CROSS_COMPILE` with `AC_DEFUN_ONCE`. Sets `WINELOADER`, `WINESERVER`, and `WINEPREFIX` to `/dev/null`.

## Control flow
Declares ordering before language/compiler probes, exports Wine-disabling variables, then runs `AC_CANONICAL_BUILD` and `AC_CANONICAL_HOST`.

## Dependencies
Uses Autoconf canonicalization helpers, which call `config.guess` and `config.sub`.

## Integration points
Called early in `configure.ac` before compiler setup.

## Risks
Disabling Wine is intentional but could surprise users relying on Wine for configure-run tests. The macro must precede compiler language setup.

## Test/build signals
Cross configure runs targeting Windows should not execute target binaries through Wine and should still identify build/host tuples.
