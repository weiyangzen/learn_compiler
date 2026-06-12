# Research: sources/nasm/asm/warnings.pl

## Purpose
Generates NASM warning metadata as C, header, or documentation output from warning definition files.

## Important APIs/data structures
Maintains `@warnings`, `%aliases`, `%prefixes`, error counters, and warning records containing name, C enum name, default state, help text, docs, and source location. Helpers include `quote_for_c`, `remove_markup`, `add_alias`, `read_warnings`, and `sort_warnings`.

## Control flow
The script parses warning definitions and aliases, sorts warning records with special handling for `other` and `all`, then emits one of three formats: C arrays/state, header enums/declarations, or nasmdoc documentation sections.

## Dependencies
Uses Perl modules `Fcntl`, `File::Find`, and `File::Basename`. Output format must match `error.h` expectations and generated include names.

## Integration points
Feeds `warnings.c` through generated `warnings_c.h` and warning declarations through generated headers. Documentation output ties user-facing warning classes to the same source definitions.

## Risks
Malformed definition lines abort or mark errors. Prefix alias generation can affect warning grouping behavior, so name changes have CLI compatibility impact.

## Test/build signals
Generation should be tested for all `c`, `h`, and `doc` modes. Build signals include matching enum counts, alias counts, defaults, and successful warning option parsing.
