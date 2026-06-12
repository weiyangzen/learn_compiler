# Research: sources/uclibc-ng/include/getopt.h

## Purpose
`getopt.h` is a thin public wrapper for getopt declarations. Its comment states it is not installed when long getopt support is disabled.

## Important APIs/data structures
This file itself defines no structs, functions, or constants. It includes `<bits/getopt.h>`, `which is expected to provide getopt`, `getopt_long`, `getopt_long_only`, `option structures`, `and globals such as optarg`, `optind`, `opterr`, `and optopt` when enabled.

## Control flow
The only control flow is include delegation. Build configuration decides whether this wrapper is installed; once included, all actual declarations come from the `bits` header.

## Dependencies
The sole direct dependency is `<bits/getopt.h>`. Feature and configuration decisions are external to this file.

## Integration points
Command-line parsers include `<getopt.h>` for POSIX/GNU option parsing. In this tree, the wrapper keeps public include paths stable while allowing the actual declarations to live in target/configured bits content.

## Risks
Because this header is only a wrapper, missing or inconsistent `<bits/getopt.h>` content causes all API failures. Code that assumes `getopt_long` exists may fail on uClibc configurations that do not install this header.

## Test/build signals
Build signals are mostly configuration/install tests: verify the header appears only when expected and that including it exposes the configured getopt APIs. Compile a small parser using `struct option`, `getopt_long`, `optarg`, `and optind` when long-option support is enabled.
