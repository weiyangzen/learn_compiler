# Research: sources/make/autopull.sh

## Purpose
Thin convenience wrapper that fetches auxiliary files omitted from the GNU Make repository, primarily gnulib and translation files.

## Important APIs/data structures
Sets `me` and `medir`, sources `bootstrap-funclib.sh`, and invokes `autopull "$@"`.

## Control flow
Local control flow is limited to sourcing the shared library.  Option parsing, gnulib preparation, translation update, submodule checks, and hooks live in `bootstrap-funclib.sh`.

## Dependencies
Requires `/bin/sh`, the sibling function library, git or a supplied `GNULIB_SRCDIR`, checksum utilities for `.po` updates, and network access unless using local sources and skipping translations.

## Integration points
Forms phase 1 of bootstrapping.  `bootstrap` calls it when pulling is requested, and maintainers can run it directly before `autogen.sh`.

## Risks
Network-sourced files can change over time unless gnulib revision and translation state are pinned.  It can update local auxiliary files and `.po` files, so it should be run in an intentional maintainer workflow.

## Test/build signals
Successful completion says to run `./autogen.sh`.  Presence of prepared gnulib sources and updated translation files are the direct signals.
