# Research: sources/pkgconf/tests/lib-sbom-files/with_dependency.json

## Purpose
Golden JSON-LD fixture for pkgconf SBOM/SPDX tests, covering two-package SPDX output that validates dependency and license relationships.

## Important APIs/Data Structures
The fixture uses SPDX 3.0.1 JSON-LD keys `@context`, `@graph`, `spdxId`, `creationInfo`, `rootElement`, and `element`. Node type counts are Agent=1, CreationInfo=1, Relationship=5, SpdxDocument=1, simplelicensing_LicenseExpression=2, software_Package=2, software_Sbom=2. Packages: `test2`, `test3`. Licenses: `BSD-2-Clause`, `BSD-4-Clause`. Relationship kinds: `hasDeclaredLicense`, `hasConcludedLicense`, `dependsOn`.

## Control Flow
The file is not executable; test flow loads or compares it as expected output from SBOM-producing commands. The graph establishes `CreationInfo`, agent identity, license expression nodes, package nodes, relationship nodes, SBOM root elements, and a final `SpdxDocument` that lists reachable elements.

## Dependencies
Depends on SPDX 3.0.1 JSON-LD vocabulary names and pkgconf's SBOM serializer producing stable identifiers, ordering, relationship names, and metadata strings.

## Integration Points
Integrated by pkgconf's SBOM fixture suite through `tests/test-runner.c` expected-output handling. Document roots include `https://github.com/pkgconf/pkgconf/software_Sbom/test2`, `https://github.com/pkgconf/pkgconf/software_Sbom/test3`.

## Risks
Golden JSON is sensitive to object ordering, identifier base policy, URI spelling, license expression spelling, and serializer field naming. Variable-substitution fixtures also depend on `.pc` metadata expansion staying stable.

## Test/Build Signals
The `sbom` Meson test suite should compare generated output with this fixture. JSON parsing should succeed, and relationship/package counts should match the expected graph shape.
