# Research: sources/nasm/autoconf/unconfig.pl

## Purpose
Generates `config/unconfig.h` from the Autoconf template by copying the bottom section that starts at the `unconfig.h` marker.

## Important APIs/data structures
Uses command-line arguments `srcdir`, `infile`, and `outfile`. Maintains a boolean output flag once the marker comment is found.

## Control flow
Opens the input file directly or relative to `srcdir`, writes include guards to the output, copies lines after the marker, appends the closing guard, and exits.

## Dependencies
Requires Perl `strict` and `File::Spec`. Input depends on `configure.ac` inserting the `/* Begin unconfig.h */` marker with `AH_BOTTOM`.

## Integration points
Called from `autogen.sh` after `autoheader`/`autoconf` regeneration to refresh `config/unconfig.h`.

## Risks
If the marker changes or disappears, the generated header contains only guards and misses attribute fallback macros. The output path is overwritten.

## Test/build signals
Regeneration should produce a non-empty `config/unconfig.h` containing attribute wrappers. Build failures around `pure_func`, `format_func3`, or related macros signal problems.
