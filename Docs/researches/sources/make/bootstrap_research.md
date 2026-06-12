# Research: sources/make/bootstrap

## Purpose
Top-level maintainer bootstrap driver that performs pull and generation phases for GNU Make checked-out sources.

## Important APIs/data structures
Recognizes options including `--pull`, `--gen`, `--gnulib-srcdir`, `--gnulib-refdir`, `--bootstrap-sync`, `--copy`, `--force`, `--no-git`, and `--skip-po`.  It calls shared functions `check_build_prerequisites`, `prepare_GNULIB_SRCDIR`, `upgrade_bootstrap`, `autopull`, and `autogen`.

## Control flow
After sourcing `bootstrap-funclib.sh`, it parses options, defaults to both phases, validates git/gnulib settings and checkout state, checks prerequisites, optionally self-updates from gnulib, exports gnulib variables, then runs `autopull` and/or `autogen` with translated options.

## Dependencies
Depends on `/bin/sh`, the shared function library, autotools prerequisites, git unless disabled with a local gnulib source, and optional network access for gnulib and translations.

## Integration points
This is the umbrella entry point for transforming a repository checkout into a tree ready for `./configure` and build.

## Risks
It can rewrite bootstrap scripts, import gnulib content, and regenerate autotools files.  Misusing `--force` or running outside a checkout bypasses safeguards.

## Test/build signals
Success through both phases leaves generated files ready for `./configure`.  `--version` exposes both script and library versions, and failures are reported through `die` with prerequisite or fetch/generation errors.
