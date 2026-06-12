# Research: sources/rust-clippy/clippy_lints/src/redundant_static_lifetimes.rs

## Purpose
This file implements `REDUNDANT_STATIC_LIFETIMES`, which removes explicit `'static` lifetimes from const and static reference types where lifetime elision already implies them.

## Important APIs/Data Structures
`RedundantStaticLifetimes` stores an `MsrvStack`. `visit_type` recursively walks AST type nodes, including arrays, slices, tuples, and references.

## Control Flow
`check_item` applies only when the `STATIC_IN_CONST` MSRV is met and the item is not expansion-generated. It visits free `const` and `static` item types. For reference types whose lifetime is explicit `'static` and whose inner type is a path, slice, array, or tuple, it suggests replacing the whole reference type with an elided reference preserving mutability.

## Dependencies
The lint uses Clippy config/MSRV support, AST item/type nodes, source snippets, early lint context, `kw::StaticLifetime`, and multipart-style diagnostics.

## Integration Points
It is an early pass and extracts MSRV attributes. It intentionally avoids associated consts because lifetime elision differs there.

## Risks
The recursive type rewrite must preserve mutability and inner type snippets. Applying the same rule to associated consts would be incorrect, so item-kind filtering is essential.

## Test/Build Signals
Tests should cover consts, statics, associated const exclusions, nested tuple/array/slice references, mutable refs, MSRV gating, and macro expansion. Build signals include AST type-kind changes.
