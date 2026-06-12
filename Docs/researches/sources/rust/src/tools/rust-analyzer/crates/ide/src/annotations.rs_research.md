# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/annotations.rs

## Purpose
This module computes code annotations shown above Rust items, including run/debug actions, implementation counts/targets, and reference lookups for types, traits, constants, methods, and enum variants.

## Important APIs/Data Structures
- `Annotation` stores the display `TextRange` and an `AnnotationKind`.
- `AnnotationKind` has `Runnable`, `HasImpls`, and `HasReferences` variants; impl/reference variants carry a `FilePosition` and lazily filled data.
- `AnnotationConfig` controls runnable, impl, reference, method-reference, enum-variant-reference, location, derive-filter, binary-target, and fixture settings.
- `AnnotationLocation` chooses between the name range and the whole item range.
- `annotations` creates unresolved annotations; `resolve_annotation` fills impl/reference data on demand.

## Control Flow
`annotations` first inserts runnable annotations from `runnables`, filtering binary targets when configured. It then walks definitions in the file with `visit_file_defs`, maps source ranges back through macro/attribute expansions, emits impl/reference annotations as configured, adds method-reference annotations from `fn_references::find_all_methods`, deduplicates through `FxIndexSet`, and sorts by range and runnable status.

## Dependencies
The module depends on HIR source mapping (`HasSource`, `InFile`, `InRealFile`, `Semantics`), `ide_db` definitions and file ranges, navigation target mapping, runnables, `goto_implementation`, `find_all_refs`, and the sibling `annotations::fn_references` module.

## Integration Points
The API is consumed through `Analysis` methods exposed by the `ide` crate. `resolve_annotation` bridges unresolved editor commands to implementation navigation and all-reference search, using `GotoImplementationConfig` and `FindAllRefsConfig`.

## Risks
Range mapping through macro expansions and attributes is delicate; annotations must appear in the original user file, not in generated HIR files. Configuration combinations can create duplicate annotations, so set semantics and deterministic sorting matter. Reference resolution can be expensive, which is why data is filled lazily.

## Test/Build Signals
The in-file tests use fixture helpers and `expect-test` to cover runnable filtering, impl/reference annotations, macro-origin behavior, enum variants, test exclusion for method references, and resolved annotation data. `cargo test -p ide annotations` is the focused signal.
