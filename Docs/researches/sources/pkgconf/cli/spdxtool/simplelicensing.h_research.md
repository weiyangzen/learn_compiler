# Research: sources/pkgconf/cli/spdxtool/simplelicensing.h

## Purpose
`spdxtool/simplelicensing.h` declares the SPDX SimpleLicensing API used by the SPDX 3 SBOM generator.

## Important APIs and Data Structures
The header exposes construction, destruction, and serialization for `spdxtool_simplelicensing_license_expression_t`, whose layout is defined in `util.h`. The serializer returns a `spdxtool_serialize_value_t` object for insertion into the JSON-LD graph.

## Control Flow
The intended flow is create a license expression from an SPDX license string, attach it to a document license list, serialize it as part of the graph, and free it through document cleanup.

## Dependencies
It includes `<stdlib.h>`, `<string.h>`, and `util.h`, and wraps declarations in `extern "C"` for C++ compatibility. Serialization types are available transitively through the included utility/header graph.

## Integration Points
`core.c` uses this API to manage unique document license entries. `serialize.c` uses it when iterating document licenses.

## Risks
The API does not make URI escaping or validation explicit; callers may assume any string is safe for IDs. The mixed capitalization in function names can be easy to mistype.

## Test and Build Signals
Compile the SPDX tool and test license expression construction/serialization through package queries with declared licenses.
