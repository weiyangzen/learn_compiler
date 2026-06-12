# Research: sources/llvm-project/polly/lib/External/isl/isl_space.c

## Purpose
This file implements `isl_space`, the metadata object that describes parameters, input/output dimensions, tuple identifiers, per-dimension identifiers, and nested wrapped relations. Spaces define the shape of isl sets, maps, affine objects, and many derived transformations.

## Important APIs and Data Structures
The key data structure is `struct isl_space` from `isl_space_private.h`: refcount, context, counts for params/input/output, tuple IDs, nested spaces, and optional dimension IDs. Major API groups include allocation (`isl_space_alloc`, `isl_space_set_alloc`, `isl_space_params_alloc`), copy-on-write lifetime (`isl_space_copy`, `isl_space_cow`, `isl_space_free`), dimension and ID accessors, tuple name/id operations, compatibility checks, dimension insertion/move/drop/add, products and joins, domain/range conversions, wrapping/unwrapping, flattening, parameter replacement/alignment, lifting, zip/curry/uncurry transforms, hashing, and ordering with `isl_space_cmp`.

## Control Flow
Most mutating APIs first perform copy-on-write, validate range/type constraints, then update counts, identifiers, tuple metadata, and nested spaces consistently. Product and factor operations compose smaller conversions such as domain/range extraction, reverse, join, wrap, and unwrap. Parameter-sensitive functions propagate parameter changes into nested spaces. Equality and matching functions compare tuple dimensions, tuple IDs, nested structure, and optionally dimension IDs or parameters.

## Dependencies
The implementation includes `isl_space_private.h`, `isl_id_private.h`, and `isl_reordering.h`. It depends on context allocation/error helpers, `isl_id` reference semantics, hash helpers, stream declarations for `isl_stream_read_space`, and generated range-check code from `check_type_range_templ.c`.

## Integration Points
`isl_space` is a core type used by nearly every isl object. Set/map constructors, parsers, printers, schedule code, affine code, parameter alignment, and tuple product transformations all rely on these APIs to keep object domains and ranges compatible.

## Risks
The file has many ownership-sensitive transformations with nested spaces and copy-on-write semantics. Incorrect parameter propagation can leave nested spaces inconsistent with parent spaces. Tuple ID semantics use pointer identity for IDs, so equality differs from string-name comparison. Dimension movement resets tuple/nested metadata for affected tuple types, which callers must expect. Many functions free inputs on error, matching isl take/give conventions.

## Test/Build Signals
Strong signals are full isl build success and broad set/map/aff parser tests. Behavioral coverage should include parameter alignment, named/unnamed dimensions, wrapping/unwrapping, products, curry/uncurry/zip, tuple compatibility checks, and hash/equality behavior.
