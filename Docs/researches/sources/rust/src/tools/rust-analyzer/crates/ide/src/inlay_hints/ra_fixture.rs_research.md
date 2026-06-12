# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/ra_fixture.rs

## Purpose

This file injects inlay hints for string literals annotated as `#[rust_analyzer::rust_fixture]`. It lets IDE inlay hints appear for virtual Rust files embedded inside fixture strings.

## Important APIs/Data Structures

- `hints` is the entry point for an `ast::Literal`.
- `Analysis::from_ra_fixture` parses and analyzes the embedded fixture.
- `RaFixtureAnalysis::files` enumerates virtual files created from the fixture.
- `UpmapFromRaFixture` maps virtual-file hint ranges back into the original string literal.
- `impl_empty_upmap_from_ra_fixture!` declares trivial upmapping for hint enums and tooltips.

## Control Flow

The function converts the current editioned file id to a real file id, casts the literal token to an AST string, and asks `Analysis::from_ra_fixture` to build an embedded analysis. For each virtual file in the fixture, it computes inlay hints using the same config and then upmaps them back to the original file/literal range. Upmapped hints are appended to the caller's accumulator.

## Dependencies

The module depends on `hir::{EditionedFileId, Semantics}`, `ide_db::ra_fixture`, `impl_empty_upmap_from_ra_fixture`, syntax AST tokens, and crate-local `Analysis`, inlay types, config, and tooltip definitions.

## Integration Points

This module bridges the main IDE analysis API back into inlay hint generation. It is used for test fixture literals so nested code gets normal inlay hints while preserving source positions in the outer file.

## Risks

Recursive analysis must be bounded by fixture detection and config. Upmapping can fail if the virtual fixture and literal ranges cannot be correlated; the implementation returns `None` in that case. It reuses the same config, so fixture-specific options must avoid unintended recursion or excessive work.

## Test/Build Signals

There are no local tests in this file, but it depends on the `ra_fixture` infrastructure and the general inlay hint tests that use fixture literals. The macro invocation ensures the involved inlay types satisfy upmapping requirements.
