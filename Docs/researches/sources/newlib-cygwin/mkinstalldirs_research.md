# Research: sources/newlib-cygwin/mkinstalldirs

## Purpose
`mkinstalldirs` creates one or more directory hierarchies for installation rules. It is an Automake-maintained helper that supports old systems lacking reliable `mkdir -p` behavior and optionally applies a requested directory mode.

## Important APIs/Data Structures
The command accepts `--help`, `--version`, optional `-m MODE`, `--` to end option parsing, and then `DIR ...`. Important variables include `dirmode`, `errstatus`, `IFS`, and `pathcomp`. The script has a fast path using GNU `mkdir -p` and a portable fallback that creates each path component in sequence.

## Control Flow
The script parses options, skips already-existing directory arguments, and exits successfully if nothing remains. Without `-m`, it probes whether `mkdir -p --version .` behaves like GNU mkdir and does not create a literal `--version` directory; with `-m`, it does a similar probe for `mkdir -m MODE -p`. If the probe succeeds, the script prints the mkdir command and `exec`s it.

If the fast path is unavailable, it splits each requested path on `/`, builds `pathcomp` component by component, prefixes relative components starting with `-` as `./...`, and runs `mkdir` where needed. When `-m` was supplied, it applies `chmod MODE` after creating a directory. It accumulates any failure in `errstatus` and exits with that value.

## Dependencies
The script depends on a POSIX shell plus `mkdir`, `rmdir`, and `chmod`. Its fast path specifically detects GNU mkdir behavior, while the fallback is intended for older Unix variants such as Solaris, NextStep, and OpenStep.

## Integration Points
Install rules and generated Makefiles can call this helper through variables such as `$(mkinstalldirs)` when creating include, library, or documentation directories. In this source subset, `newlib/Makefile.am` uses `$(mkinstalldirs)` in its header installation recipe.

## Risks
The fallback path is more verbose and slower than GNU `mkdir -p`, but it avoids known parallel-safety issues on older Solaris mkdir. Some test cleanup paths use unquoted directory names, so unusual mode strings or path names can be problematic. The script prints commands to standard output, which may be noisy but is normal for install helpers.

## Test/Build Signals
`./mkinstalldirs --help` and `--version` should work. Creating nested directories with and without `-m` should exit zero and produce existing directories. In build logs, fast-path output like `mkdir -p -- ...` or `mkdir -m MODE -p -- ...` indicates GNU mkdir was detected.
