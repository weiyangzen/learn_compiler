# Research: sources/rust/src/tools/rust-analyzer/crates/test-utils/src/fixture.rs

## Purpose
Parses rust-analyzer fixture strings containing file metadata, project metadata, minicore/proc-macro declarations, and source text.

## Important APIs/data structures
`Fixture` stores per-file path, crate/dependency metadata, cfgs, edition, env, crate attrs, source-root/library flags, text, and line number. `MiniCore` stores activated/valid flags. `FixtureWithProjectMeta` stores parsed files plus global metadata. Main APIs are `FixtureWithProjectMeta::parse` and `parse_meta_line`.

## Control flow
Parsing trims indentation, consumes optional global directives in fixed order, creates a default `/main.rs` when no file markers exist, then scans `//-` metadata lines and appends ordinary lines to current fixture text. Metadata components are parsed by key and validated with assertions.

## Dependencies
Depends on `rustc_hash::FxHashMap`, `stdx::trim_indent`, and standard iteration utilities.

## Integration points
`test-fixture` uses this parser to construct database changes. `test-utils::lib` re-exports the fixture types.

## Risks
Metadata syntax is strict: invalid indentation, unknown keys, bad paths, and extern-prelude/deps mismatches panic. Global metadata order matters.

## Test/build signals
Downstream fixture-heavy tests exercise this parser; related marker/tag extraction tests live in `test-utils/src/lib.rs`.
