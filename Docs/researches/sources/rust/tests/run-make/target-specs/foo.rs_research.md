# Research: sources/rust/tests/run-make/target-specs/foo.rs

## Purpose
This Rust crate fixture participates in the `target-specs` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 30 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `start`, `_foo`, `_main`.
- Named types/constants/statics include `Copy`, `PointeeSized`, `MetaSized`, `Sized`.
- Compiler/test-facing attributes include `lang = "copy"`, `lang = "pointee_sized"`, `lang = "meta_sized"`, `lang = "sized"`, `lang = "freeze"`, `lang = "start"`.

## Control Flow
- Control enters through the declared Rust item(s) `start`, `_foo`, `_main`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.

## Dependencies
- Compiler behavior is influenced by attributes such as `lang = "copy"`, `lang = "pointee_sized"`, `lang = "meta_sized"`, `lang = "sized"`, `lang = "freeze"`, `lang = "start"`.

## Integration Points
- This file integrates with the `target-specs` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It also touches custom target or target-spec validation paths.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.
- Feature-gated code is intentionally unstable and may need harness updates as compiler gates evolve.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
