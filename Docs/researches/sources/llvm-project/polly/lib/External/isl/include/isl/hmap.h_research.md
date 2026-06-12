# Research: sources/llvm-project/polly/lib/External/isl/include/isl/hmap.h

## Purpose
`hmap.h` is a macro-template public header for declaring typed isl hash maps. It is included after defining key, value, suffix, and map-name macros, and it emits a type-specific API over the generic implementation in `hmap_templ.c`.

## Important APIs/Data Structures
The header declares an exported opaque `ISL_HMAP` struct and typedef. It emits allocation, copy, free, and context accessors; lookup APIs `try_get`, `has`, and `get`; mutators `set` and `drop`; traversal APIs `foreach` and `every`; optional equality through `ISL_HMAP_IS_EQUAL`; optional string parsing through `ISL_HMAP_HAVE_READ_FROM_STR`; and printing/string/dump functions. Return types use `ISL_MAYBE(ISL_VAL)` for `try_get`.

## Control Flow
An instantiating header defines `ISL_KEY`, `ISL_VAL`, `ISL_HMAP_SUFFIX`, and `ISL_HMAP`, then includes this file. The macro helpers paste those tokens into concrete function names, after which the header undefines the template macros to avoid leaking them to later includes. Consumers then use the generated concrete names, such as `isl_id_to_id_set`.

## Dependencies
The template includes `isl/ctx.h`, `isl/maybe.h`, and `isl/printer.h`. Instantiating headers must provide the key/value type declarations and matching maybe-value declarations where needed. The implementation additionally expects key/value copy/free/equality/hash/read/print macros or functions as configured by the instantiation.

## Integration Points
This file is directly used by `id_to_ast_expr.h`, `id_to_id.h`, and `id_to_pw_aff.h` in this work item. It provides a shared API shape for isl typed maps, allowing clients to learn one set of operations across multiple key/value combinations while preserving strong C typedefs at the public boundary.

## Risks
This is intentionally not a normal standalone include: including it without defining the required macros will fail. Macro name generation can produce confusing diagnostics when an instantiation omits required key/value support. The optional equality and parsing APIs only appear when the corresponding macros are defined, so downstream code must not assume every hmap instantiation has identical surface area.

## Test/Build Signals
The best build signal is compiling concrete instantiations and their generated implementation units. Tests should instantiate maps with representative key/value types, then exercise allocation, copy-on-write mutation, lookup, traversal, equality when enabled, string parsing when enabled, printing, and cleanup.
