# Research: sources/nasm/autoconf/helpers/compile

## Purpose
Automake helper wrapper for compilers that do not understand Unix-style `-c -o`, with special handling for Microsoft `cl`.

## Important APIs/data structures
Shell functions include `func_file_conv`, `func_cl_dashL`, `func_cl_dashl`, and `func_cl_wrapper`. State variables track path conversion mode, library paths, shared-link mode, and rewritten linker options.

## Control flow
The script parses help/version or compiler command arguments, rewrites options for `cl` where needed, performs file path conversion on Windows-like hosts, and falls back to compile/link command execution with temporary-output handling.

## Dependencies
Bundled from Automake; uses POSIX shell utilities plus optional `cmd`, `cygpath`, or `winepath` for host path conversion.

## Integration points
Referenced by generated `configure`/Makefile machinery through `AC_CONFIG_AUX_DIR(autoconf/helpers)`. It supports NASM's cross-platform build probes.

## Risks
Windows path conversion and library lookup are environment-sensitive. Stale Automake helper versions can mis-handle newer compiler flags.

## Test/build signals
Configure and compile tests on MSVC, MinGW, Cygwin, and Unix compilers validate this helper. `--version` reports scriptversion `2018-03-07.03`.
