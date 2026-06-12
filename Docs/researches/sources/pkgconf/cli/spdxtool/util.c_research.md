# Research: sources/pkgconf/cli/spdxtool/util.c

## Purpose
`spdxtool/util.c` provides shared utility functions for the SPDX 3 tool: global SPDX settings, URI/URL ID generation, timestamp formatting, string normalization, and tuple-variable lookup.

## Important APIs and Data Structures
Settings are stored in the pkgconf client's global tuple namespace under keys such as `spdx_uri_root`, `spdx_version`, and `spdx_license`. A custom flag bit `SPDXTOOL_SEPARATOR_COLON` in `client->flags` switches generated ID separators from `/` to `:`. `last_id` is a file-static counter for integer SPDX IDs.

Public helpers include setters/getters for URI root, separator, SPDX version, and license; `spdxtool_util_get_spdx_id_int()`, `spdxtool_util_get_spdx_id_string()`, time helpers, `spdxtool_util_string_correction()`, and `spdxtool_util_tuple_lookup()`.

## Control Flow
Setters call `spdxtool_util_set_key()`, which writes a global tuple using either the supplied value or a default. ID helpers read the configured URI root and separator, join path components in a `pkgconf_buffer_t`, and return a frozen heap string. Time helpers use `gmtime()` and `strftime()`. Tuple lookup builds a bytecode eval context, finds a variable, evaluates it into a buffer, and returns a frozen string.

## Dependencies
The file depends on libpkgconf tuple, variable/bytecode evaluation, buffer, stdinc, and trace APIs. It uses C library time, string, allocation, and ctype functions.

## Integration Points
`spdxtool/main.c` configures utility settings before generating SPDX objects. `core.c`, `software.c`, and `simplelicensing.c` rely on these helpers for SPDX IDs and tuple lookup. The URI separator flag shares the same `client->flags` field as libpkgconf package flags, so its bit value must not collide with active libpkgconf flags.

## Risks
`last_id` is global static state, so IDs are process-global and not thread-safe. ID generation does not percent-encode path components. `spdxtool_util_string_correction()` calls `tolower()` before casting to unsigned char, which can be undefined for negative `char` values. If tuple evaluation fails after appending partial output, `spdxtool_util_tuple_lookup()` returns NULL without finalizing the buffer.

## Test and Build Signals
Tests should cover default and custom URI roots, slash versus colon separators, deterministic integer ID increments, fixed and current timestamps, string correction, and tuple lookup for variables containing nested references.
