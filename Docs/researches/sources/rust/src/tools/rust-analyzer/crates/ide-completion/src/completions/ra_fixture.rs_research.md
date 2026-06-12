# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/ra_fixture.rs

## Purpose

This file injects completions inside string literals annotated as rust-analyzer fixture strings. It lets completion inside a `#[rust_analyzer::rust_fixture]` string analyze the string content as a virtual Rust file and then map completion items back to the original string.

## Important APIs/Data Structures

The entry point is `complete_ra_fixture(acc, ctx, original, expanded) -> Option<()>`.

It uses `RaFixtureAnalysis::analyze_ra_fixture`, `analysis.map_offset_down`, the top-level `crate::completions` function, and `UpmapFromRaFixture` to transform virtual completions back to the host file. The `impl_empty_upmap_from_ra_fixture!` macro declares trivial upmapping for completion label, kind, relevance, and ref mode types.

## Control Flow

The function analyzes the original and expanded string with the configured RA fixture settings. It maps the host cursor offset into the virtual fixture file, runs completion against the fixture database and virtual file position via `hir::attach_db_allow_change`, upmaps resulting completion items to the host file id, and appends them to the current accumulator.

Any failed analysis, offset mapping, completion run, or upmap returns `None` and leaves the accumulator unchanged.

## Dependencies

This file depends on HIR file-position wrappers, `ide_db::ra_fixture`, the shared completion pipeline, and completion item type definitions that must be upmappable.

## Integration Points

It integrates with `CompletionAnalysis::String`, specifically for strings recognized as RA fixtures. It recursively invokes the same completion engine, so it is sensitive to completion config, trigger character, and nested analysis database state.

## Risks

Recursive completion in a virtual database can fail if offsets are mapped incorrectly or if string escaping changes the expanded content. Upmapping must preserve edits, labels, relevance, and references so that virtual completions apply correctly to the original string literal.

## Test/Build Signals

The local test verifies that a fixture string offers functions, locals, builtin types, keywords, and snippets from the virtual Rust content. Broader fixture and string completion tests should catch mapping regressions.
