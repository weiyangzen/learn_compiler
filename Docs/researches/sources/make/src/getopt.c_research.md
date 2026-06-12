# Research: sources/make/src/getopt.c

## Purpose

`getopt.c` provides GNU getopt option parsing when the system C library does not already supply a compatible implementation. It supports short options, long options through `_getopt_internal`, option arguments, optional arguments, argument permutation, POSIX ordering behavior, and `-W` long-option compatibility.

## Important APIs/Data Structures

- Public globals: `optarg`, `optind`, `opterr`, and `optopt`.
- Internal globals: `__getopt_initialized`, `nextchar`, `ordering`, `posixly_correct`, `first_nonopt`, and `last_nonopt`.
- `enum { REQUIRE_ORDER, PERMUTE, RETURN_IN_ORDER }` selects non-option handling.
- `exchange(char **argv)` permutes option and non-option argument segments.
- `_getopt_initialize(int argc, char *const *argv, const char *optstring)` resets scanner state and chooses ordering mode.
- `_getopt_internal(...)` implements short and long option scanning.
- `getopt(int argc, char *const *argv, const char *optstring)` is the public short-option wrapper.
- Optional `TEST` main provides a standalone test harness.

## Control Flow

On first use, `_getopt_internal` initializes state, honoring `optind == 0`, `optstring` prefixes `+` or `-`, and `POSIXLY_CORRECT`. It then skips or permutes non-options depending on ordering mode. The special argument `--` ends option scanning and positions `optind` at remaining non-options.

For long options, the scanner finds the name end, checks exact and abbreviated matches, reports ambiguity or unknown options, handles `=` arguments, required arguments, optional flags, and return values. If long-option matching is not applicable, it scans one short option character from the current argv element, handles invalid options, required or optional arguments, and POSIX `-W foo` long-option syntax.

## Dependencies

The file can be elided when glibc already supplies the required interface version. Otherwise it depends on `getopt.h`, `gettext.h`, selected standard headers, and platform configuration macros. Under `_LIBC`, it also integrates with libc-specific non-option flags and initialization hooks.

## Integration Points

GNU Make's command-line parser can use this implementation through the standard getopt globals and wrapper. Long-option users call `_getopt_internal` or wrappers declared in `getopt.h` elsewhere in the source tree. Error messages are internationalized through `gettext`.

## Risks

This is imported/canonical GNU library code, so local changes risk diverging from libc behavior. The parser mutates `argv` during permutation despite const-looking prototypes. Global state means callers must reset `optind` or `__getopt_initialized` correctly for repeated parses. Abbreviated long-option ambiguity, optional arguments, `POSIXLY_CORRECT`, and `-W` handling are compatibility-sensitive. The `ELIDE_CODE` path changes whether this object contributes symbols at build time.

## Test/Build Signals

Build signals include successful compilation both with and without `ELIDE_CODE`, plus no symbol conflicts with system getopt. Runtime tests should cover short options, clustered short options, required and optional arguments, invalid options, `--`, non-option permutation, `POSIXLY_CORRECT`, `+` and `-` optstring modes, long options, abbreviations, ambiguous long options, and `-W` long-option dispatch.
