# Research: sources/pkgconf/cli/spdxtool/util.h

## Purpose
`spdxtool/util.h` centralizes SPDX tool struct definitions and utility prototypes shared by all SPDX 3 modules.

## Important APIs and Data Structures
The header defines `SPDXTOOL_SEPARATOR_COLON` and structs for core agent, creation info, SPDX document, software SBOM, simple licensing expression, and core relationship. It also declares setters/getters for SPDX tool global settings, SPDX ID generation, ISO8601 time creation, string correction, and tuple lookup.

## Control Flow
The header has no runtime flow. It establishes the object model that `core.c`, `software.c`, `simplelicensing.c`, `serialize.c`, and `main.c` allocate, mutate, serialize, and free.

## Dependencies
It includes `<libpkgconf/libpkgconf.h>` and `<time.h>`, making pkgconf list/package/client types available to all SPDX modules. Declarations are wrapped for C++ linkage.

## Integration Points
Every SPDX tool module includes this header directly or transitively. Struct field changes affect constructors, free functions, serializers, and graph assembly. The client flag constant integrates utility behavior with libpkgconf client state.

## Risks
The structs expose raw pointers and list fields publicly, so modules can mutate ownership-sensitive fields without compiler enforcement. `SPDXTOOL_SEPARATOR_COLON` must remain distinct from libpkgconf client flags used at the same time.

## Test and Build Signals
Any layout change should be validated by a full spdxtool build and a JSON generation test. Memory-checking runs are useful because most structs own heap strings and list nodes.
