# Research: sources/nasm/autoconf/m4/pa_lang_seen_list.m4

## Purpose
Returns the list of Autoconf languages used so far, optionally intersected with a subset.

## Important APIs/data structures
Defines `PA_LANG_SEEN_LIST(subset)` and uses the m4 set `PA_LANG_SEEN_SET`.

## Control flow
If no subset is supplied, returns the full tracked set. If a subset is supplied, builds an m4 set for the subset and returns its intersection with the seen set.

## Dependencies
Depends on `pa_lang_seen_set.m4` and m4 set operations.

## Integration points
Feeds `PA_LANG_FOREACH`, which in turn supports multi-language flag validation.

## Risks
Set ordering and the use of `m4_cdr` are m4-sensitive; malformed subset quoting can drop or corrupt language names.

## Test/build signals
Autoconf generation should succeed, and flag probes should be limited to languages previously selected by configure.
