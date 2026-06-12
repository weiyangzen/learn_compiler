# Research: sources/pkgconf/tests/lib-sbom-files/meta_package-use-uri-spdx-base-id.json

## Purpose
Golden JSON-LD fixture for pkgconf SBOM/SPDX tests, covering multi-package meta-package SPDX output using URI-style IDs with a distfiles base.

## Important APIs/Data Structures
The fixture uses SPDX 3.0.1 JSON-LD keys `@context`, `@graph`, `spdxId`, `creationInfo`, `rootElement`, and `element`. Node type counts are Agent=1, CreationInfo=1, Relationship=23, SpdxDocument=1, simplelicensing_LicenseExpression=5, software_Package=7, software_Sbom=7. Packages: `meta_package`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`. Licenses: `BSD-2-Clause`, `BSD-1-Clause`, `BSD-4-Clause`, `MIT`, `Apache-2.0`. Relationship kinds: `hasDeclaredLicense`, `hasConcludedLicense`, `dependsOn`.

## Control Flow
The file is not executable; test flow loads or compares it as expected output from SBOM-producing commands. The graph establishes `CreationInfo`, agent identity, license expression nodes, package nodes, relationship nodes, SBOM root elements, and a final `SpdxDocument` that lists reachable elements.

## Dependencies
Depends on SPDX 3.0.1 JSON-LD vocabulary names and pkgconf's SBOM serializer producing stable identifiers, ordering, relationship names, and metadata strings.

## Integration Points
Integrated by pkgconf's SBOM fixture suite through `tests/test-runner.c` expected-output handling. Document roots include `distfiles.ariadne.space:pkgconf:software_Sbom:meta_package`, `distfiles.ariadne.space:pkgconf:software_Sbom:test1`, `distfiles.ariadne.space:pkgconf:software_Sbom:test2`, `distfiles.ariadne.space:pkgconf:software_Sbom:test3`, `distfiles.ariadne.space:pkgconf:software_Sbom:test4`, `distfiles.ariadne.space:pkgconf:software_Sbom:test5`, and 1 more.

## Risks
Golden JSON is sensitive to object ordering, identifier base policy, URI spelling, license expression spelling, and serializer field naming. Variable-substitution fixtures also depend on `.pc` metadata expansion staying stable.

## Test/Build Signals
The `sbom` Meson test suite should compare generated output with this fixture. JSON parsing should succeed, and relationship/package counts should match the expected graph shape.
