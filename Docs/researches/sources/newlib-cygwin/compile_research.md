# Research: sources/newlib-cygwin/compile

## Purpose
`compile` is an Automake compiler wrapper for compilers that do not understand the common `-c -o output.o source.c` form. It also contains special translation logic for Microsoft `cl`.

## Important APIs/data structures
The public interface is `compile PROGRAM [ARGS]`. Important shell variables include `ofile`, `cfile`, `cofile`, `lockdir`, `file_conv`, `lib_path`, `shared`, and `linker_opts`. Helper functions are `func_file_conv`, `func_cl_dashL`, `func_cl_dashl`, and `func_cl_wrapper`.

## Control flow
The script handles help/version, dispatches `cl` invocations into a Windows-specific argument translator, otherwise scans arguments for an object `-o` and a `.c` source. If no rewrite is needed it execs the compiler unchanged. If rewriting is needed, it compiles without relying on `-o`, locks on the expected object name, then renames the compiler-produced object to the requested output.

## Dependencies
It depends on POSIX shell behavior, `sed`, `mkdir`, `rmdir`, `mv`, and optional Windows path converters. The `cl` path uses MSVC-style switches such as `-Fo`, `-Fe`, `-LIBPATH`, and `-link`.

## Integration points
Configure and Automake-generated rules insert this helper as an auxiliary script when compiler feature probes show that direct `-c -o` handling is not portable.

## Risks
The lock directory has a documented kill-window race. The wrapper only recognizes `.c` for generic rewriting, and Windows path conversion can produce surprising results under mixed Cygwin/MinGW/Wine environments.

## Test/build signals
Successful object generation in parallel builds is the main signal. Failures show as missing renamed object files, stuck lock directories, or rejected translated options from `cl`.
