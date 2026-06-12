# Research: sources/make/build.sh

## Purpose
Bootstraps a GNU Make binary when no working `make` program is available by reading generated make/config files and compiling/linking sources directly with the configured compiler.

## Important APIs/data structures
Important functions are `die`, `usage`, `get_mk_var`, `compile`, and `convert`.  It consumes `build.cfg`, `Makefile`, `lib/Makefile`, `config.status`, `OBJEXT`, `DEFS`, `CC`, `AR`, `ARFLAGS`, and `LOADLIBES`.

## Control flow
It sources `build.cfg`, parses `-k`, extracts object lists from generated Makefiles, converts gnulib built headers via `config.status`, compiles gnulib objects into `libgnu.a`, compiles GNU Make objects, links `makenew`, then renames it to `make`.

## Dependencies
Requires a completed `configure` run, a C compiler, archiver, generated Makefiles, `sed`, `tr`, `grep`, and `config.status`.  It assumes source lists in generated Makefiles remain simple enough for `get_mk_var`.

## Integration points
This is the self-hosting fallback referenced by configured output through `AC_CONFIG_LINKS([build.sh:build.sh])`.

## Risks
The Makefile parser is intentionally limited and can break if Automake output becomes more complex.  `convert` has hard-coded gnulib header replacement knowledge, so new gnulib templates may need updates.

## Test/build signals
A successful run prints `done.` and leaves `$OUTDIR/make$EXEEXT`.  A subsequent use of that binary to run the normal build or tests is the strongest validation.
