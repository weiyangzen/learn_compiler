# Research: sources/pkgconf/libpkgconf/buffer.c

## Purpose
`buffer.c` implements dynamically managed string/byte buffers used throughout libpkgconf for rendering, parsing, variable expansion, path construction, and serialization.

## Important APIs and Data Structures
The module operates on `pkgconf_buffer_t`, which tracks `base` and `end` pointers. Public functions append strings, slices, formatted strings, and bytes; prepend text; trim bytes; finalize buffers; write buffers to streams; join string lists; test prefix/containment/equality; substitute text; and escape bytes in configured spans. Allocation sizes are rounded by `target_allocation_size()`.

## Control Flow
Append operations compute the new length, reallocate the buffer, copy data, and maintain NUL termination. Formatted append uses `vsnprintf()` to size a temporary buffer before appending. Join iterates a NULL-terminated varargs list and inserts delimiters between existing entries. Search helpers operate on empty-string fallbacks. Substitution and escaping iterate byte-by-byte from source to destination, appending replacements or backslash escapes.

## Dependencies
The file depends on libpkgconf standard includes, buffer/span helper declarations, output helpers, allocation, string, stdio, and variadic formatting APIs.

## Integration Points
Almost every higher-level module in this subset uses buffers: CLI output rendering, SPDX ID generation, JSON serialization, variable bytecode evaluation, path list rendering, and SBOM text generation. Functions returning frozen buffers transfer heap ownership to callers through APIs declared elsewhere.

## Risks
`pkgconf_buffer_trim_byte()` assumes the buffer is non-empty; callers must enforce that or risk underflow. Many functions return false on allocation failure, but some callers ignore those returns. `pkgconf_buffer_subst()` uses `src->base` directly after checking length, so source buffers must be properly initialized. Reallocating on every pushed byte is simple but can be expensive for large output despite allocation rounding.

## Test and Build Signals
Unit tests should cover appending to empty and non-empty buffers, formatted append, prepend with NULL and non-NULL text, trim, join, prefix/contains/match, substitution with empty and non-empty patterns, escape spans, and failure behavior under allocation fault injection.
