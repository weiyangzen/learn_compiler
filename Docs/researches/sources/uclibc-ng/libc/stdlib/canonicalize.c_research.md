# Research: sources/uclibc-ng/libc/stdlib/canonicalize.c

## Purpose

`sources/uclibc-ng/libc/stdlib/canonicalize.c` implements GNU-style canonical path allocation through `canonicalize_file_name`.

## Important APIs/Data Structures

Visible functions are `canonicalize_file_name`; compile-time selectors are `none`; aliases/visibility entries are `none`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data structures are the input pathname and malloc-managed resolved path returned to the caller.

## Control Flow

The function delegates to `realpath` with a NULL output buffer so libc allocates the canonical absolute path, then returns that buffer or NULL on failure.

## Dependencies

Depends on `stdlib.h`, `realpath`, and malloc behavior.

## Integration Points

Integrates with path-resolution APIs and callers that expect GNU `canonicalize_file_name` ownership semantics.

## Risks

Risks include allocation failure, symlink/path resolution errno propagation, and caller ownership of the returned buffer.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
