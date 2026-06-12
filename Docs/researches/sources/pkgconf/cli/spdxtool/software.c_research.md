# Research: sources/pkgconf/cli/spdxtool/software.c

## Purpose
`spdxtool/software.c` implements SPDX 3 Software profile objects for SBOMs and packages. It serializes resolved pkgconf packages into JSON-LD package nodes and creates dependency/license relationship objects on the surrounding SPDX document.

## Important APIs and Data Structures
The main structure is `spdxtool_software_sbom_t`, containing `spdx_id`, type, creation info, SBOM type, a document pointer, and a root package pointer. Public APIs are `spdxtool_software_sbom_new()`, `spdxtool_software_sbom_free()`, `spdxtool_software_sbom_to_object()`, and `spdxtool_software_package_to_object()`.

The package serializer reads tuple variables previously installed by `spdxtool/main.c`: `creationInfo`, `spdxId`, `agent`, `hasDeclaredLicense`, and `hasConcludedLicense`. It uses libpkgconf license lists as relationship destination containers.

## Control Flow
SBOM serialization builds arrays for SBOM type, root element, and element relationships. It scans the root package's required dependencies to create dependency relationship element IDs, adds declared/concluded license relationship IDs when present, emits the SBOM object, and registers the root package with the document.

Package serialization emits package metadata, copyright text, homepage, download location, version, license relationships, and dependency relationships. License expressions are converted into destination IDs, copied into relationship target lists, and attached to document relationships. Dependency relationships are generated for each required dependency match.

## Dependencies
This file depends on libpkgconf package, dependency, license, tuple, buffer, and list APIs. It depends on local `util`, `serialize`, `software`, and `core` modules.

## Integration Points
`serialize.c` calls SBOM serialization before package serialization, because SBOM serialization registers packages in the document. Package serialization then adds relationships that are serialized later in the graph. `spdxtool/main.c` is responsible for setting package tuple variables before this module reads them.

## Risks
Dependency loops and large graphs can create many relationship objects and in-memory JSON nodes. The code assumes `dep->match` is non-NULL while iterating required dependencies. `relations` is freed before later dependency generation, but error paths before `pkgconf_license_free(&relations)` can leak list contents. Relationship IDs and package IDs are generated from raw package IDs and license strings without URL escaping.

## Test and Build Signals
Tests should cover packages with no copyright, explicit copyright lines, homepage/source fields, declared licenses, no licenses, direct dependencies, and missing optional metadata. JSON output should contain SBOM, package, hasDeclaredLicense, hasConcludedLicense, and dependsOn relationships in the final graph.
