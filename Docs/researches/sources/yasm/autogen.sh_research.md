# Research: sources/yasm/autogen.sh

## Purpose
This shell bootstrap script regenerates Yasm's Autotools build system and runs `configure --enable-maintainer-mode`.

## Important APIs/Data Structures
Important variables are `ACLOCAL_FLAGS`, `package`, `srcdir`, and `DIE`. It probes required tools `aclocal`, `autoconf`, `autoheader`, and `automake`.

## Control Flow
It changes to the source directory, verifies tool availability, creates `config` if needed, removes stale generated files and `autom4te.cache`, runs `aclocal`, `autoheader`, `automake -a`, `autoconf`, then invokes `configure --enable-maintainer-mode` with user arguments.

## Dependencies
Depends on POSIX shell and installed Autotools. Gettext checks are present but commented out.

## Integration Points
Used by developers and CI before Autotools builds from source checkouts; GitHub Actions invokes it directly.

## Risks
It deletes generated configure/build artifacts in the source tree. `automake -a` is not fatal in this script because `|| exit 1` is commented out. Running configure as part of bootstrap can surprise users expecting generation only.

## Test/Build Signals
Successful completion leaves a configured tree ready for `make`; missing tools produce explanatory errors and exit 1.
