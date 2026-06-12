# Research: sources/yasm/libyasm/genmodule.c

## Purpose

`genmodule.c` is a build-time generator that reads a `module.in` template plus a Makefile or Makefile.am, discovers `YASM_MODULES` entries, and writes an auto-generated `module.c` registration source.

## Important APIs/Data Structures

- Constants define fixed limits: output filename `module.c`, max module name length, max line length, max modules, and max includes.
- `include` queue nodes hold Makefile include filenames discovered from Automake input.
- `main()` is the only function. It parses arguments, discovers modules, expands template directives, writes output, and frees module strings.

## Control Flow

The program expects exactly two arguments: template path and makefile path. It seeds an include queue with the provided Makefile, detects whether it is `.am`, then processes queued files. For Automake files it follows `include <file>` lines. It scans for `YASM_MODULES =` or `YASM_MODULES +=`, handles backslash continuations, and splits whitespace-delimited module names into the `modules` array.

After discovery it opens `module.c`, emits an auto-generated header, reads the template, and replaces directive lines. `MODULES_<type>_...` lines generate registration entries matching module names with the directive type prefix. `EXTERN_LIST` emits extern declarations by splitting each module name at its first underscore.

## Dependencies

This is a standalone build utility using standard C I/O, allocation, string, and character APIs plus `compat-queue.h` for `STAILQ`. It does not depend on libyasm runtime allocation or diagnostics.

## Integration Points

The build system runs this tool to regenerate `module.c` from configured module lists. Generated extern declarations and registration entries bind module implementations named like `yasm_<module>_LTX_<type>` into libyasm's module registry.

## Risks

- Fixed-size arrays lack bounds checks for more than `MAXMODULES`, module names longer than `MAXNAME`, and lines longer than `MAXLINE`.
- Include handling does not resolve paths relative to the including Makefile; comments note that the starting path is not handled relatively.
- The line-continuation whitespace trimming branch mutates through `strp` in a way that is easy to break if parsing changes.
- Failure paths can return without freeing all queued include/module allocations, acceptable for a short-lived tool but relevant for leak checks.
- Output filename is fixed to the current working directory.

## Test/Build Signals

Primary signals are build-system regeneration of `module.c` and successful compilation/linkage of generated externs. Tests should cover Makefile and Makefile.am input, include traversal, `=` versus `+=`, continuation lines, and template replacement for multiple module categories.
