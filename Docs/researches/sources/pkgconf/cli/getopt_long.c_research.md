# Research: sources/pkgconf/cli/getopt_long.c

## Purpose
`getopt_long.c` provides a bundled BSD-derived implementation of `getopt()`, `getopt_long()`, and `getopt_long_only()` under pkgconf-prefixed symbol names. It gives pkgconf consistent long-option behavior across platforms and avoids relying on a system GNU getopt implementation.

## Important APIs and Data Structures
The public globals are `pkg_opterr`, `pkg_optind`, `pkg_optopt`, `pkg_optreset`, and `pkg_optarg`. The parser consumes arrays of `struct pkg_option` from `getopt_long.h`. Internal state includes `place`, `nonopt_start`, and `nonopt_end` for scanning and argument permutation.

Important functions are `parse_long_options()`, `getopt_internal()`, `permute_args()`, and public wrappers `pkg_getopt()`, `pkg_getopt_long()`, and `pkg_getopt_long_only()`. The local `PKGCONF_HACK_LOGICAL_OR_ALL_VALUES` changes long option flag behavior so option values are ORed into the target flag word rather than assigned.

## Control Flow
`getopt_internal()` advances through argv, optionally permutes non-options, handles `--`, identifies long options when applicable, and falls back to short option parsing. `parse_long_options()` detects exact and partial long-option matches, rejects ambiguous abbreviations, assigns required or optional arguments, updates flag targets or returns option values, and reports errors according to `pkg_opterr` and leading colon behavior.

## Dependencies
The implementation depends only on standard C/POSIX headers available in the source and the local option struct definition. It conditionally includes `<unistd.h>` outside Windows and has optional `GNU_COMPATIBLE` branches for GNU-style diagnostics and prefix tracking.

## Integration Points
All three pkgconf command line tools in this subset use `pkg_getopt_long_only()` with option arrays that often OR flag bits into `uint64_t` state. The global parser state means tools run as separate processes are safe, but in-process repeated calls need `pkg_optreset` or `pkg_optind` reset behavior.

## Risks
The implementation mutates argv when permutation is enabled, so callers must tolerate reordered arguments. Missing required arguments can decrement `pkg_optind` in `parse_long_options()`, making parser state delicate around errors. The OR-all-values behavior is nonstandard; option arrays expecting assignment semantics would behave differently. The parser uses global state, so it is not thread-safe or reentrant.

## Test and Build Signals
Useful tests include exact long options, abbreviated options, ambiguous abbreviations, `--option=value`, required-argument errors, `--`, non-option permutation, `pkg_optreset`, and long-only single-dash options. CLI smoke tests with multiple flags in different orders validate the OR behavior.
