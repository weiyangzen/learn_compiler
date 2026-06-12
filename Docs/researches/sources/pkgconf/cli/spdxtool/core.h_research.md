# Research: sources/pkgconf/cli/spdxtool/core.h

## Purpose
`spdxtool/core.h` declares the SPDX core object API used by the SPDX 3 SBOM generator. It exposes constructors, destructors, document mutation helpers, and serializers.

## Important APIs and Data Structures
The header declares APIs for agents, creation info, SPDX documents, relationships, and document membership. The actual struct layouts are in `util.h`; this header intentionally presents operations over those types. It also exposes conversion to `spdxtool_serialize_value_t` so callers can build JSON-LD graphs without directly encoding fields.

## Control Flow
The header has no runtime flow. The intended sequence is create agent and creation info, create document, add licenses/packages/elements/relationships as package traversal proceeds, serialize with `spdxtool_core_spdx_document_to_object()`, then free the document and supporting objects.

## Dependencies
It includes `util.h` for type definitions and `serialize.h` for value tree types. It is C++ compatible through `extern "C"` guards.

## Integration Points
`spdxtool/main.c`, `software.c`, `serialize.c`, and `simplelicensing.c` rely on this header to coordinate object ownership and serialization. The document add functions are the main integration surface between package traversal and final JSON generation.

## Risks
Because ownership rules are not visible in every prototype, callers need to know which add functions copy inputs and which take ownership. In particular, relationships own their `to` list pointer after construction. API changes here ripple through all SPDX tool modules.

## Test and Build Signals
Build all spdxtool sources together to catch prototype drift. Tests should ensure constructors reject NULL mandatory inputs, free functions accept NULL, and serializers produce valid JSON value objects for populated core structures.
