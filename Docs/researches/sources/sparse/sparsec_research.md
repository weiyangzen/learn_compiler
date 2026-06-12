# Research: sources/sparse/sparsec

## Purpose
`sparsec` is a GCC-like shell driver that compiles C through `sparse-llvm`, lowers LLVM bitcode with `llc`, assembles it, and optionally links it with `gcc`.

## Important APIs/Data Structures
There are no in-memory data structures. Script state is held in `SPARSEOPTS`, `DIRNAME`, `NEED_LINK`, `OUTFILE`, `TMPFILE`, `LLC`, and `LLC_ARCH_OPTS`.

## Control Flow
The script rejects an empty argument list. It parses `-o` and `-c`, forwarding all other arguments to `sparse-llvm`. It creates a temporary object path, finds `llc` through `LLVM_CONFIG`, pipes `sparse-llvm` output through `llc` and `as`, then either links with `gcc` or moves the temporary object to the requested output.

## Dependencies
It depends on POSIX `sh`, `mktemp`, `llvm-config`, `llc`, `as`, `gcc`, and the adjacent `sparse-llvm` executable. Cygwin gets extra `llc` exception model and triple options.

## Integration Points
This wraps the LLVM backend as a user-facing compiler command and accepts Sparse/GCC-like options for source files and compilation mode.

## Risks
Option parsing is minimal: many GCC options are forwarded blindly and may not be understood by `sparse-llvm`. `set +e` allows later commands to run after failures. The temporary file is cleaned only on the link path, and pipeline failure handling is weak.

## Test/Build Signals
Signals include `sparsec input.c` producing `a.out`, `sparsec -c -o file.o input.c` producing an object, and failure behavior when `llc`, `as`, or `gcc` are missing.
