# Research: sources/newlib-cygwin/config.sub

## Purpose
`config.sub` validates and canonicalizes user-supplied GNU configuration names. It maps aliases and partial machine names into canonical CPU-vendor-OS or CPU-vendor-kernel-OS strings.

## Important APIs/data structures
The command-line API accepts exactly one configuration name, plus `--help`, `--time-stamp`, and `--version`. Internal parsing uses `field1` through `field4`, `basic_machine`, `basic_os`, and large CPU, vendor, kernel, and OS `case` tables.

## Control flow
The script parses options, rejects missing or excessive arguments, splits the input on `-`, resolves ambiguous two- and three-part names, expands many historical aliases, validates CPU and OS components, fills missing vendor defaults, and prints the canonical configuration or exits with an error.

## Dependencies
It is intentionally self-contained POSIX/Bourne shell using standard text processing only. It is paired conceptually with `config.guess`, whose detected names should already be acceptable input here.

## Integration points
Autoconf canonicalization macros call this helper for `--build`, `--host`, and `--target`. Its output drives `config/acx.m4` noncanonical aliases, top-level directory naming, target library selection, and Makefile conditionals.

## Risks
The platform database is time-sensitive; unsupported new CPU or OS names fail even if the package could otherwise build. The special `*local*` passthrough can bypass normal validation.

## Test/build signals
`./config.sub x86_64-linux-gnu` should print a canonical result and exit 0, while invalid names exit 1 with diagnostics. `--time-stamp` reports `2021-10-27`, which helps diagnose stale canonicalization support.
