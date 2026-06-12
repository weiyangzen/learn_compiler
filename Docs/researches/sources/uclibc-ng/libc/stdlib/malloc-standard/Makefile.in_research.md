# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/Makefile.in

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/Makefile.in` selects the dlmalloc-derived standard allocator objects for uClibc builds.

## Important APIs/Data Structures

Important build variables include malloc-standard source lists, object lists, feature guards, and clean target rules.

## Control Flow

The fragment enumerates allocator sources, maps them to build output objects, contributes them to libc object lists, and participates in clean rules.

## Dependencies

Depends on the top-level uClibc make system, configuration variables such as `UCLIBC_HAS_FLOATS`, `UCLIBC_HAS_WCHAR`, `UCLIBC_HAS_XLOCALE`, `UCLIBC_HAS_PTY`, and included allocator fragments.

## Integration Points

Integrates stdlib and allocator sources into the libc archive/shared-library build and controls which ABI entry points exist for a given configuration.

## Risks

Risks include accidentally omitting a feature-gated object, creating duplicate symbols between multi-source fragments, or failing to clean generated objects after configuration changes.

## Test/Build Signals

Build signals are make dependency expansion, successful libc object compilation for representative configurations, and clean-target removal of stdlib object suffixes.
