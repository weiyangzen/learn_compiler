# Research: sources/rust/tests/run-make/sanitizer-cdylib-link/program.rs

## Purpose
This binary entry point fixture participates in the `sanitizer-cdylib-link` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 9 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `overflow`, `main`.
- Compiler/test-facing attributes include `cfg_attr(windows, link(name = "library.dll.lib", modifiers = "+verbatim"))`, `cfg_attr(not(windows), link(name = "library"))`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/sanitizer-cdylib-link/library.rs`.
- Compiler behavior is influenced by attributes such as `cfg_attr(windows, link(name = "library.dll.lib", modifiers = "+verbatim"))`, `cfg_attr(not(windows), link(name = "library"))`.

## Integration Points
- This file integrates with the `sanitizer-cdylib-link` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `library.rs`.
- It participates in linker selection or link-artifact validation.
- It is tied to sanitizer link/runtime coverage.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
