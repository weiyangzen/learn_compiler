# Research: sources/rust/compiler/rustc_public_bridge/src/context/impls.rs

## Purpose

`context/impls.rs` implements most `CompilerCtxt` query helpers, providing rustc-side access to items, MIR bodies, traits, generics, predicates, crates, layouts, instances, constants, names, spans, and metadata.

## Important APIs and Data Structures

- Implements `TyHelpers`, `TypingEnvHelpers`, and `AllocRangeHelpers`.
- `CompilerCtxt` methods expose target endian/pointer size, entry function, local items, MIR bodies, body availability, foreign modules/items, functions/statics, trait declarations/impls, generics, predicates, crate metadata, and rustc type/instance utilities.
- Uses `BodyBuilder` for monomorphic MIR body generation and `filter_def_ids` for crate-level definition scans.

## Control Flow

Most methods are direct rustc query wrappers over `tcx`. Filtering helpers inspect `DefKind` before returning function or static defs. Body availability excludes intrinsic placeholders that must be overridden, unavailable MIR, and trivial constants. Predicate methods flatten rustc predicate clauses into kind/span pairs. Crate and trait methods iterate local plus external rustc metadata as needed.

## Dependencies

The file depends heavily on `rustc_middle`, `rustc_hir`, `rustc_session`, `rustc_span`, `rustc_target`, `rustc_abi`, bridge `Tables`, `Bridge`, `Error`, `BodyBuilder`, and `filter_def_ids`.

## Integration Points

`rustc_public` public APIs call into `CompilerCtxt` through the global context to answer stable queries. Conversion modules use this context for lifting, names, layouts, constants, trait refs, body construction, and allocation information.

## Risks

This file is the largest rustc internal API surface in the bridge. Many methods unwrap metadata or assume specific rustc query behavior. Body availability and intrinsic handling are policy-sensitive. Any rustc query signature or semantic change can alter stable API behavior.

## Test and Build Signals

Signals include compiling against rustc internals, querying local/external crates, foreign modules, trait declarations and impls, generic predicates, function/static lists, MIR body availability, monomorphic bodies, layouts, constants, spans, and name formatting.
