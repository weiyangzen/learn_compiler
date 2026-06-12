# Research: sources/rust/src/tools/rustfmt/tests/mod-resolver/test-submodule-issue-5119/tests/test1/sub3/sub4.rs

## Purpose
Module-resolution fixture for rustfmt. It models a specific module tree edge case under `tests/mod-resolver` and is used as formatter input, not as production library code. The file is empty, intentionally representing one side of a module-resolution ambiguity.

## Important APIs/Data Structures
The visible Rust surface is minimal or empty module declarations. These declarations are important because rustfmt follows `mod` items and `#[path]` attributes.

## Control Flow
The root fixture is formatted by the mod-resolver tests. rustfmt parses this file, follows module declarations or path attributes where applicable, and records formatted files or resolution errors.

## Dependencies
Depends on sibling files in the same fixture directory according to Rust module lookup rules. It also depends on rustfmt module-resolution code respecting skip markers and path attributes.

## Integration Points
Integrates with `src/test/mod_resolver.rs` and CLI module-resolution diagnostics in `tests/rustfmt/main.rs`.

## Risks
Small filename or directory changes alter the module graph. Empty files and duplicated `a.rs`/`a/mod.rs` layouts are intentional and should not be "cleaned up" casually.

## Test/Build Signals
Signal is the expected set of files reported as formatted or the expected module-resolution error from the associated test.
