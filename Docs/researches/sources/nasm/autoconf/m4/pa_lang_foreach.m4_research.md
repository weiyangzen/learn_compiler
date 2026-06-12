# Research: sources/nasm/autoconf/m4/pa_lang_foreach.m4

## Purpose
Runs a macro body once for each previously seen Autoconf language in an optional subset.

## Important APIs/data structures
Defines `_PA_LANG_FOREACH` and `PA_LANG_FOREACH(subset, body)`.

## Control flow
Computes a seen-language list with `PA_LANG_SEEN_LIST`, then pushes each language, expands the body, and pops the language.

## Dependencies
Requires `PA_LANG_SEEN_LIST` and Autoconf `AC_LANG_PUSH`/`AC_LANG_POP`.

## Integration points
Used by flag-probing macros that must validate a flag for every affected language already encountered.

## Risks
The macro depends on the language-seen tracking override being installed early enough.

## Test/build signals
Configure traces should show probes in relevant language contexts and no unbalanced language push/pop errors.
