# Research: sources/pkgconf/cli/spdxtool/core.c

## Purpose
`spdxtool/core.c` implements SPDX 3 core object construction, ownership cleanup, and JSON-LD serialization helpers for agents, creation info, SPDX documents, document elements, licenses, packages, and relationships.

## Important APIs and Data Structures
The file works with structs declared in `util.h`: `spdxtool_core_agent_t`, `spdxtool_core_creation_info_t`, `spdxtool_core_spdx_document_t`, and `spdxtool_core_relationship_t`. Constructors allocate and copy string fields; `*_to_object()` functions convert these structs into `spdxtool_serialize_value_t` trees; free functions release owned strings and list nodes.

Document lists include `licenses`, `element`, `rootElement`, `relationships`, and `packages`. Relationship `to` values are stored as a `pkgconf_list_t *`, commonly populated with license or package ID strings using libpkgconf license list helpers.

## Control Flow
Constructors validate required inputs, allocate structures, duplicate strings, and report allocation failures through `pkgconf_error()`. The SPDX document serializer builds root and element arrays from already registered SBOMs/elements/packages, then emits document fields. Add functions allocate list nodes and append licenses, element IDs, relationships, or package pointers. Relationship serialization builds an array of destination IDs from the `to` list.

## Dependencies
This file depends on `util.h` for ID generation and struct definitions, `serialize.h` for JSON value construction, `software.h` for SBOM cleanup references, and `simplelicensing.h` for license expression objects. It uses libpkgconf lists, nodes, package pointers, and error reporting.

## Integration Points
`spdxtool/main.c` creates core agent, creation info, and document objects, while `software.c` populates the document with packages and relationships during serialization. `serialize.c` calls the core `*_to_object()` functions when building the final `@graph`.

## Risks
Ownership is subtle: document `packages` does not own `pkgconf_pkg_t` objects, but it does own relationships, SBOM list entries, element strings, and license expression objects. `spdxtool_core_spdx_document_add_license()` inserts a license before adding its element; if adding the element fails, the license remains in the document. Callers must avoid passing stack-owned `pkgconf_list_t` relationship targets because relationship free paths own the pointer.

## Test and Build Signals
Unit-level tests should construct and free each object type, serialize an empty document, add duplicate licenses, add relationships with multiple destinations, and verify all generated JSON fields. Integration tests should run `spdxtool` on packages with dependencies and licenses, then parse the output as JSON.
