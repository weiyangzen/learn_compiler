# Research: sources/musl/src/temp/mktemp.c

## Purpose

generates a unique temporary pathname without opening it, using access checks to avoid existing names.

## Important APIs/Data Structures

Important macros/constants in this file include: `_GNU_SOURCE`.

## Control Flow

The code validates the template suffix, randomizes the XXXXXX portion with __randname, then retries creation or existence checks until a unique name is found or attempts are exhausted. File-creating variants use exclusive open flags; directory variants call mkdir.

## Dependencies

Included headers: `<string.h>`, `<stdlib.h>`, `<errno.h>`, `<sys/stat.h>`.

Runtime/library helpers referenced include: `strlen`.

Behavior depends on errno/error propagation.

## Integration Points

This file integrates with temporary-file creation APIs and lower-level open/mkdir/access/random-name helpers.

## Risks

- The main risk is semantic drift from the standard interface despite the implementation being small.

## Test/Build Signals

- Build signal: `sources/musl/src/temp/mktemp.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: temporary-name tests verify template mutation, uniqueness retries, exclusive creation, suffix preservation, directory creation, and errno on invalid templates.
