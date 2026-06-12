# Research: sources/musl/src/temp/mkostemp.c

## Purpose

creates a unique temporary file from a template with caller-supplied open flags.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `mkostemp()`.

Important macros/constants in this file include: `_BSD_SOURCE`.

## Control Flow

The code validates the template suffix, randomizes the XXXXXX portion with __randname, then retries creation or existence checks until a unique name is found or attempts are exhausted. File-creating variants use exclusive open flags; directory variants call mkdir.

## Dependencies

Included headers: `<stdlib.h>`.

## Integration Points

Symbols such as `mkostemp` integrate this file with temporary-file creation APIs and lower-level open/mkdir/access/random-name helpers.

## Risks

- The main risk is semantic drift from the standard interface despite the implementation being small.

## Test/Build Signals

- Build signal: `sources/musl/src/temp/mkostemp.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: temporary-name tests verify template mutation, uniqueness retries, exclusive creation, suffix preservation, directory creation, and errno on invalid templates.
