# Research: sources/rust/tests/ui/rust-2018/auxiliary/dummy-crate.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `dummy-crate`. Source comments summarize the scenario as: intentionally blank, used because we need an extern crate for `removing-extern-crate.rs` but don't care about what's in it.. In compiletest terms, it is an auxiliary crate or helper for sibling UI tests.

## Important APIs/Data Structures
- No named Rust API/data item is declared; the file is directive-driven or data-only.

## Control Flow
- The file has minimal executable structure; its value is in directives, attributes, or textual content consumed by the UI harness.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- As an auxiliary source, its public symbols/macros/attributes are intended to be consumed by sibling tests rather than validated alone.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 0.
- Source size: 2 line(s), 130 byte(s), from the listed file only.
