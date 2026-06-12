# Research: sources/newlib-cygwin/include/libiberty.h

## Purpose

`libiberty.h` declares the libiberty utility interface used across GNU toolchain components. It collects portable replacements and convenience APIs for argument vectors, path handling, memory allocation, temporary files, error/signal names, subprocess pipelines, formatting, alloca helpers, and byte/string utilities.

## Important APIs/Data Structures

Argument-vector APIs include `buildargv`, `freeargv`, `dupargv`, `expandargv`, `writeargv`, and `countargv`. Path and file helpers include `lbasename`, `dos_lbasename`, `unix_lbasename`, `lrealpath`, `fdmatch`, `choose_tmpdir`, `choose_temp_base`, `make_temp_file`, and `unlink_if_ordinary`. Allocation helpers include `xmalloc`, `xrealloc`, `xcalloc`, `xstrdup`, `xstrndup`, `xmemdup`, `xasprintf`, `xvasprintf`, and typed macros such as `XNEW`, `XCNEWVEC`, `XRESIZEVAR`, and `XOBNEW`. Subprocess execution uses opaque `struct pex_obj`, flags such as `PEX_USE_PIPES`, `PEX_LAST`, and `PEX_STDERR_TO_PIPE`, and functions `pex_init`, `pex_run`, `pex_run_in_environment`, `pex_input_file`, `pex_input_pipe`, `pex_read_output`, `pex_read_err`, `pex_get_status`, `pex_get_times`, `pex_free`, and `pex_one`. Compatibility prototypes cover functions such as `asprintf`, `vasprintf`, `snprintf`, `strnlen`, `strverscmp`, `strtol`, `strtoul`, `strtoll`, and `strtoull` when system headers lack declarations.

## Control Flow

The header has no implementations, but its APIs define common call sequences. For subprocesses, callers create a `pex_obj`, optionally supply input, run one or more commands, read output or errors, collect status/timing, and free the object. For allocation, callers use fail-fast `x*` functions that report through `xmalloc_failed` and exit through `xexit` on failure. Conditional preprocessor blocks expose only prototypes that will not conflict with system declarations.

## Dependencies

The header includes `ansidecl.h`, `<stddef.h>`, `<stdarg.h>`, and `<stdio.h>`, and its attributes depend on macros such as `ATTRIBUTE_MALLOC`, `ATTRIBUTE_RETURNS_NONNULL`, and `ATTRIBUTE_PRINTF`. Some macros require `alloca`, `strlen`, `memcpy`, `free`, or obstack declarations to be visible in consumers. Feature-test macros such as `HAVE_DECL_*`, `HAVE_LONG_LONG`, `GCC_VERSION`, and platform macros control declarations.

## Integration Points

Libiberty is a shared support layer for GCC, binutils, GDB, and related tools. This header is the stable include point for command-line parsing, response-file expansion, diagnostic-safe allocation, portable process execution, CRC/hex helpers, and compatibility shims used by host tools.

## Risks

Several macros evaluate arguments in non-obvious ways: `ACONCAT` explicitly evaluates arguments twice, and `ASTRDUP` depends on `alloca`, `strlen`, and `memcpy`. Conditional declarations must stay aligned with configure results or they can conflict with system headers. `xmalloc`-style APIs do not return on allocation failure, so library code using them inherits fail-fast behavior. `pex_run` has stateful restrictions around `PEX_LAST` and readback APIs that callers must follow.

## Test/Build Signals

Build signals include clean compilation on hosts with and without native declarations for the compatibility functions. Runtime signals include correct response-file expansion, path basename behavior for Unix and DOS separators, fail-fast allocation diagnostics, pipeline execution with captured stdout/stderr, accurate `pex_get_status` and `pex_get_times`, and no temporary-file leaks when `PEX_SAVE_TEMPS` is not set.
