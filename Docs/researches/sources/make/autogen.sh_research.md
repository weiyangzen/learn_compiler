# Research: sources/make/autogen.sh

## Purpose
Thin convenience wrapper that regenerates GNU Make's autotools files from checked-out sources.

## Important APIs/data structures
Sets `me` and `medir`, sources `bootstrap-funclib.sh`, and delegates all arguments to the `autogen` shell function.

## Control flow
No option parsing occurs locally.  All control flow is in the sourced function library, including prerequisite checks, gnulib import, gettext/autopoint work, and `autoreconf` invocation.

## Dependencies
Requires `/bin/sh`, a readable sibling `bootstrap-funclib.sh`, project `bootstrap.conf` when present, and autotools/gnulib tools as checked by the library.

## Integration points
Used after `autopull.sh` or `bootstrap --gen` to produce `configure`, `Makefile.in`, `config.h.in`, gettext files, and auxiliary build scripts.

## Risks
Its behavior is entirely coupled to the function library version.  Running it in a non-checkout or dirty generated workspace can rewrite many generated files.

## Test/build signals
Successful completion prints that `./configure` can now be run.  Generated autotools files and a subsequent successful `./configure` are the practical build signals.
