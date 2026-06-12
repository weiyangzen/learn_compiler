# Research: sources/pkgconf/cli/spdxtool/serialize.h

## Purpose
`spdxtool/serialize.h` declares the JSON value-tree types and inline constructors used by the SPDX 3 tool. It provides the public API for creating strings, ints, booleans, nulls, objects, arrays, and for appending values to containers.

## Important APIs and Data Structures
The header defines `spdxtool_serialize_type_t`, `spdxtool_serialize_value_t`, `spdxtool_serialize_object_t`, `spdxtool_serialize_object_list_t`, and `spdxtool_serialize_array_t`. Non-inline functions handle serialization, duplication, add-take insertion, allocation of object/array containers, recursive frees, and complete SBOM serialization. Inline helpers wrap common value construction and object/array append patterns.

## Control Flow
Inline constructors allocate a value, set the type tag, and copy or attach payloads. Object and array add helpers forward to add-take functions, transferring ownership of newly constructed values or child containers. Optional string helpers skip NULL input instead of emitting a JSON field or array element.

## Dependencies
The header includes `<stdlib.h>`, `<string.h>`, and `util.h`, which pulls in libpkgconf types. It uses `bool` through included project headers and supports C++ consumers through `extern "C"`.

## Integration Points
All SPDX domain modules build their JSON representation through these helpers, so they share the same memory ownership model and formatting implementation. `spdxtool_serialize_sbom()` is the final assembly point used by the command line driver.

## Risks
The header contains substantial inline allocation logic, so bugs or ownership misunderstandings are replicated across all callers. `spdxtool_serialize_value_string(NULL)` returns NULL rather than a JSON null or empty string; callers using non-optional helpers must handle that failure. Object/array wrapper constructors take ownership of child containers only if value allocation succeeds.

## Test and Build Signals
Compile all SPDX modules to catch inline/API mismatches. Unit tests should cover each inline helper, NULL optional behavior, ownership transfer through object/array add helpers, and recursive cleanup through the implementation functions.
