# Research: sources/pkgconf/cli/spdxtool/serialize.c

## Purpose
`spdxtool/serialize.c` provides a small JSON value-tree implementation and serializer for SPDX 3 JSON-LD output. It also assembles the complete SBOM `@graph` from core, software, relationship, and license objects.

## Important APIs and Data Structures
The core value type is `spdxtool_serialize_value_t`, which can hold strings, ints, booleans, null, object lists, or arrays. Object entries are `spdxtool_serialize_object_t`; object lists and arrays use libpkgconf `pkgconf_list_t` nodes. Key APIs are `spdxtool_serialize_value_to_buf()`, `spdxtool_serialize_object_add_take()`, `spdxtool_serialize_array_add_take()`, list/array constructors, recursive free functions, and `spdxtool_serialize_sbom()`.

## Control Flow
Serialization recursively switches on value type, escapes strings, indents objects and arrays by four spaces per level, and emits commas between list entries. Add-take functions allocate list nodes, transfer ownership of values into object or array containers, and free values on failure. `spdxtool_serialize_sbom()` creates the root object, adds `@context`, appends core objects and document-owned licenses/SBOMs/packages/relationships to `@graph`, appends the document last, and wraps the graph in the root object.

## Dependencies
The file depends on local `util`, `core`, `software`, `simplelicensing`, and `serialize` headers plus libpkgconf buffers/lists. It relies on each domain module's `*_to_object()` serializer to return owned value trees suitable for array insertion.

## Integration Points
`spdxtool/main.c` calls `spdxtool_serialize_sbom()` after graph traversal. `core.c`, `software.c`, and `simplelicensing.c` use the add helpers to build JSON object values. The output buffer is ultimately written through `pkgconf_output_file_fmt()`.

## Risks
The serializer does not escape object keys, only string values; current keys are constants, but dynamic keys would need escaping. `serialize_escape_string()` checks `*p < 0x20` on `char`, which may behave unexpectedly for negative signed char bytes. All output is built in memory before writing, so very large dependency graphs can consume significant memory. Add-take ownership requires callers not to free values after successful insertion.

## Test and Build Signals
Tests should serialize every value type, nested arrays/objects, strings requiring JSON escapes, null values, and allocation-failure paths if fault injection is available. Full `spdxtool` output should be parsed by a JSON parser and inspected for graph ordering assumptions.
