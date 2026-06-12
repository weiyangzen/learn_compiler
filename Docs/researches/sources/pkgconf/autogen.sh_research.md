# Research: sources/pkgconf/autogen.sh

## Purpose
`autogen.sh` bootstraps the pkgconf autotools build system by running libtoolize, aclocal, autoheader, autoconf, and automake from the repository top level.

## Important APIs/Data Structures
The script defines `TOP_DIR`, `LAST_DIR`, tool variables `AUTOCONF`, `ACLOCAL`, `AUTOHEADER`, `AUTOMAKE`, and `LIBTOOLIZE`, plus functions `dump_help_screen()`, `parse_options()`, and `run_or_die()`. It recognizes `-h/--help` and `-n`.

## Control Flow
The script verifies `configure.ac` exists under `TOP_DIR`, parses options, changes to `TOP_DIR`, and runs each autotools command via `run_or_die()`. `run_or_die()` logs the command and exits immediately if it returns nonzero.

## Dependencies
It depends on POSIX shell, `configure.ac`, libtoolize, aclocal, autoheader, autoconf, and automake. Environment variables can override each tool command.

## Integration Points
The release workflow and autotools CI jobs call this script before `./configure`. It prepares the generated files that consume `Makefile.am`.

## Risks
The help mentions `-n` as skipping CVS changelog creation, but no later step uses `SKIP_CVS_CHANGELOG`; that option is effectively inert. `LAST_DIR` is assigned but unused. Tool commands are executed as simple command plus options, so command paths containing spaces are not supported.

## Test/Build Signals
Success is completion of `libtoolize --install`, `aclocal`, `autoheader`, `autoconf`, and `automake --add-missing`, followed by a working `./configure`.
