# Research: sources/nasm/autogen.sh

## Purpose
Regenerates NASM Autoconf and Automake support files, then cleans generated configure outputs so the tree is ready for a fresh configure run.

## Important APIs/data structures
Shell variables include `recheck`, `config`, `AUTOCONF`, `AUTOMAKE`, `ACLOCAL`, `AUTOHEADER`, `autolib`, and `ACLOCAL_PATH`. Options are `--recheck` and `--clearenv`.

## Control flow
Parses options, chooses autotool commands, creates helper directories, updates helper scripts from Automake when newer, refreshes aclocal macros, runs `autoheader` and `autoconf`, creates `autoconf/clean.sh`, runs cleanup, regenerates `config/unconfig.h` with Perl, and optionally reruns `configure` with prior arguments.

## Dependencies
Requires shell, Autoconf, Automake, aclocal, autoheader, optional Perl, and NASM's `autoconf/unconfig.pl`.

## Integration points
Maintains generated build-system artifacts consumed by `configure.ac`, `autoconf/m4/*.m4`, `config/config.h.in`, and `config/unconfig.h`.

## Risks
Moving old macro directories and helper files can disrupt local uncommitted build-system edits. `--recheck` depends on `config.status --config` quoting.

## Test/build signals
Successful run regenerates `configure`, `config/config.h.in`, `autoconf/aclocal.m4`, helper scripts, and `config/unconfig.h`; a subsequent `./configure` should succeed.
