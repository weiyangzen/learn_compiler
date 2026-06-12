# Research: sources/llvm-project/polly/lib/External/isl/isl_space_private.h

## Purpose
This private header defines the internal layout of `isl_space` and declares internal helpers that operate on spaces. It is used by isl implementation files that need direct access to space internals or non-public operations.

## Important APIs and Data Structures
`struct isl_space` contains a reference count, `isl_ctx`, parameter/input/output counts, tuple IDs for domain/range or set positions, nested wrapped spaces, and an optional flat array of dimension IDs. Declared helpers include copy-on-write, underlying-space construction, hash functions, tuple and parameter compatibility checks, wrapping checks, reset/flatten operations, parameter replacement, ID copying, lifting, bind/unbind helpers, reverse-wrapped transforms, comparison, and `isl_stream_read_space`.

## Control Flow
The header itself does not implement control flow. Its declarations support implementation patterns where callers validate shapes, perform copy-on-write, mutate tuple/nested fields, and preserve parameter consistency.

## Dependencies
It includes `isl/space.h`, `isl/hash.h`, `isl/id_type.h`, and `isl/stream.h`. Those provide public type declarations, hash types, ID types, and parser stream type references.

## Integration Points
This header is the shared internal contract for `isl_space.c` and other modules that need to inspect or manipulate nested space structure. It bridges public space APIs with lower-level set/map/aff implementations.

## Risks
Direct field access can bypass invariants enforced by public APIs. Nested spaces and tuple IDs have ownership semantics that require consistent reference handling. Because this is private, changes can ripple through many isl internals.

## Test/Build Signals
Any compile failure in modules including this header signals a private ABI mismatch. Runtime validation comes from tests that exercise space compatibility, parameter alignment, wrapping, and parser functions.
