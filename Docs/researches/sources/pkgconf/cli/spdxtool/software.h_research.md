# Research: sources/pkgconf/cli/spdxtool/software.h

## Purpose
`spdxtool/software.h` declares SPDX Software profile functions for SBOM and package serialization.

## Important APIs and Data Structures
The header exposes `spdxtool_software_sbom_new()`, `spdxtool_software_sbom_free()`, `spdxtool_software_package_to_object()`, and `spdxtool_software_sbom_to_object()`. The `spdxtool_software_sbom_t` layout is in `util.h`.

## Control Flow
Callers create an SBOM object for a root package, set its document and root package pointers, serialize SBOM objects to register packages/elements, then serialize packages and relationships through the broader graph serializer.

## Dependencies
It includes `util.h` for libpkgconf and SPDX type declarations and wraps prototypes in C++ guards.

## Integration Points
`spdxtool/main.c` creates SBOM instances during package traversal. `serialize.c` calls the serializers while assembling `@graph`. `core.c` frees SBOMs through document cleanup.

## Risks
The constructor covers only owned string fields; callers must set `spdx_document` and `rootElement` before serialization. Package pointers are borrowed, so the solved pkgconf graph must outlive serialization.

## Test and Build Signals
Build tests should compile all SPDX modules together. Runtime tests should ensure SBOM serialization fails cleanly when required pointers are absent and succeeds when traversal has populated them.
