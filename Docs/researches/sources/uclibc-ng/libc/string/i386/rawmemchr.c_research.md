# Research: sources/uclibc-ng/libc/string/i386/rawmemchr.c

## Purpose
This file provides the C implementation for `rawmemchr in the i386 string area. In libc terms`, `rawmemchr scans forward for a byte with the caller responsible for guaranteeing that the byte exists; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. For i386`, `the C body relies heavily on inline assembly exposed by the local i386 string.h` layer.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `rawmemchr`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `rawmemchr` scans forward for a byte with the caller responsible for guaranteeing that the byte exists.

## Control Flow
- The unbounded scan assumes a match exists, so it can omit the length-exhaustion branch present in memchr.

## Dependencies
- `string.h` include.

## Integration Points
- Publishes or helps publish the libc `rawmemchr` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `i386`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Inline x86 assembly constraints can be miscompiled if compiler assumptions, clobbers, or inlining expectations change.

## Test/Build Signals
- Source size signal: `24` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.
