# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/Makefile

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/Makefile` is the directory make entry that includes the stdlib build fragment for uClibc.

## Important APIs/Data Structures

Important build variables are `top_srcdir`, `subdirs`, included make fragments, and libc object lists assembled downstream.

## Control Flow

Make includes this file from the top-level build, adds `libc/stdlib` to subdirs, and delegates object selection to `Makefile.in` fragments.

## Dependencies

Depends on the top-level uClibc make system, configuration variables such as `UCLIBC_HAS_FLOATS`, `UCLIBC_HAS_WCHAR`, `UCLIBC_HAS_XLOCALE`, `UCLIBC_HAS_PTY`, and included allocator fragments.

## Integration Points

Integrates stdlib and allocator sources into the libc archive/shared-library build and controls which ABI entry points exist for a given configuration.

## Risks

Risks include accidentally omitting a feature-gated object, creating duplicate symbols between multi-source fragments, or failing to clean generated objects after configuration changes.

## Test/Build Signals

Build signals are make dependency expansion, successful libc object compilation for representative configurations, and clean-target removal of stdlib object suffixes.
