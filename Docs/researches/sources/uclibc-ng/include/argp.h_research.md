# Research: sources/uclibc-ng/include/argp.h

## Purpose
This header exposes the GNU argp hierarchical command-line parser interface, adapted for uClibc.

## Important APIs/Data Structures
Key structures are `struct argp_option`, `struct argp`, `struct argp_child`, `and struct argp_state. It defines option flags (OPTION_ARG_OPTIONAL`, `OPTION_ALIAS`, `etc.)`, `parser keys (ARGP_KEY_*)`, `parse flags (ARGP_NO_EXIT`, `ARGP_IN_ORDER`, `etc.)`, `help flags`, `global variables such as argp_program_version`, `and functions including argp_parse`, `argp_help`, `argp_state_help`, `argp_usage`, `argp_error`, `and argp_failure`.

## Control Flow
No implementation flow is present, but the documented parser callback protocol is central: argp invokes user parsers with initialization, option, argument, end, success, and error keys while managing child parser state.

## Dependencies
It depends on `<stdio.h>`, `<ctype.h>`, `<limits.h>`, `<errno.h>`, compiler attribute support, and feature macros controlling extern inline behavior.

## Integration Points
Applications and uClibc utilities can use this as a higher-level parser over getopt. Implementations must provide the declared argp functions and globals.

## Risks
The API is GNU-specific and relatively large. Fallback definitions for compiler attributes are locally introduced and later undefined, so include-order interactions should be watched.

## Test/Build Signals
Compile a small program with an `argp` table and `argp_parse`; help output and parser callback sequencing validate runtime integration.
