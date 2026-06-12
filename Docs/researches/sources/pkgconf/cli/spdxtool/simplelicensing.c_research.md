# Research: sources/pkgconf/cli/spdxtool/simplelicensing.c

## Purpose
`spdxtool/simplelicensing.c` implements SPDX 3 SimpleLicensing license-expression objects. It constructs, frees, and serializes license expression nodes referenced by package license relationships.

## Important APIs and Data Structures
The main structure is `spdxtool_simplelicensing_license_expression_t`, containing a constant type string, generated `spdx_id`, and copied `license_expression`. Public functions are `spdxtool_simplelicensing_licenseExpression_new()`, `spdxtool_simplelicensing_licenseExpression_free()`, and `spdxtool_simplelicensing_licenseExpression_to_object()`.

## Control Flow
The constructor validates client and license input, allocates the expression, sets the type, duplicates the license text, and generates an SPDX ID using `spdxtool_util_get_spdx_id_string()`. The serializer creates an object list and emits `type`, `creationInfo`, `spdxId`, and `simplelicensing_licenseExpression`, returning an owned serialize value.

## Dependencies
This file depends on `util.h` for ID generation and struct definitions, `serialize.h` for object construction, and libpkgconf error reporting. It includes `software.h` and `core.h` for the broader SPDX tool type context.

## Integration Points
`core.c` creates these objects when adding unique licenses to an SPDX document. `serialize.c` serializes the document's license list before SBOM/package/relationship objects.

## Risks
License text is used directly in the generated SPDX ID, so complex SPDX expressions with spaces, parentheses, or operators may produce awkward or invalid URI path components. The serializer assumes a non-NULL expression and creation info. Naming uses `licenseExpression` in C APIs but emits SPDX field names expected by the current JSON model.

## Test and Build Signals
Tests should construct expressions for simple and compound licenses, serialize them, parse the JSON, and verify cleanup. Integration should confirm duplicate licenses are represented once in the document.
