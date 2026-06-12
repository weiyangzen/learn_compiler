# Research: sources/uclibc-ng/libc/stdlib/gcvt.c

## Purpose

`sources/uclibc-ng/libc/stdlib/gcvt.c` implements legacy floating-to-string conversion through stdio formatting.

## Important APIs/Data Structures

Visible functions are `none`; compile-time selectors are `MAX_NDIGIT`; aliases/visibility entries are `none`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data structures are the caller buffer, requested digit count, and intermediate printf format selected to produce the result.

## Control Flow

The function bounds the digit count, formats the double into the caller buffer using libc formatting support, and returns the buffer pointer.

## Dependencies

Depends on `stdio.h`, `stdlib.h`, and the printf floating-point formatter when float support is enabled.

## Integration Points

Integrates with legacy stdlib conversion ABI and the shared printf engine.

## Risks

Risks include caller buffer size assumptions, digit-count clamping, locale/rounding behavior inherited from printf, and feature gating when floats are disabled.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
