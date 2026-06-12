# Research: sources/nasm/autoconf/m4/pa_lang_seen_set.m4

## Purpose
Tracks which Autoconf languages have been selected during configure macro expansion.

## Important APIs/data structures
Renames `_AC_LANG_SET` to `_PA_LANG_SET`, defines a replacement `_AC_LANG_SET`, stores names in `_pa_lang_seen_set`, and exposes `PA_LANG_SEEN_SET`.

## Control flow
On each language transition after the initial implicit transition, adds the destination language to the m4 set, then calls the original language setter.

## Dependencies
Uses Autoconf internals (`_AC_LANG_SET`) and m4 set functions.

## Integration points
Foundation for `PA_LANG_SEEN_LIST` and `PA_LANG_FOREACH`, enabling flag probes over only relevant languages.

## Risks
Overrides an Autoconf internal macro, so Autoconf version changes can break it. Initial language-transition filtering is subtle.

## Test/build signals
`autoconf` generation and configure language switching should complete without recursion or missing macro errors.
