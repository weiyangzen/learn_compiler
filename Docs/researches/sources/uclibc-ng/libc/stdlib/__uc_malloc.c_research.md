# Research: sources/uclibc-ng/libc/stdlib/__uc_malloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/__uc_malloc.c` provides a minimal internal allocator symbol used by uClibc support code.

## Important APIs/Data Structures

Visible functions are `libc_hidden_data_def`; compile-time selectors are `none`; aliases/visibility entries are `__uc_malloc`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data is the requested size and whichever allocation primitive is selected by the libc configuration.

## Control Flow

The helper forwards allocation requests to the configured allocator path and exposes the hidden `__uc_malloc` interface for internal code that needs allocation before or outside normal public wrappers.

## Dependencies

Depends on `stdlib.h`, `unistd.h`, `malloc.h`, public or hidden malloc symbols, and libc hidden-data annotations.

## Integration Points

Integrates with libc internals that need a small allocation helper without binding directly to public malloc names.

## Risks

Risks include allocator initialization order, hidden-symbol visibility, and behavior in low-memory paths where callers may not expect full malloc semantics.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
