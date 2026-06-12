# Research: sources/rust/tests/run-make/target-cpu-native/foo.rs

## Purpose
This Rust crate fixture participates in the `target-cpu-native` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 9 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `with_neon`.
- Compiler/test-facing attributes include `cfg(target_feature = "neon")`, `target_feature(enable = "neon")`, `unsafe(no_mangle)`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.

## Dependencies
- Compiler behavior is influenced by attributes such as `cfg(target_feature = "neon")`, `target_feature(enable = "neon")`, `unsafe(no_mangle)`.

## Integration Points
- This file integrates with the `target-cpu-native` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It also touches custom target or target-spec validation paths.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
