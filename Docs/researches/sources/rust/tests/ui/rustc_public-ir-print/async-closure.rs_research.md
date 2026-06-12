# Research: sources/rust/tests/ui/rustc_public-ir-print/async-closure.rs
## Purpose
This listed file exercises rustc public IR printing output stability for `async-closure`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `foo`

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2024`.
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z unpretty=stable-mir --crate-type lib -C panic=abort -Zmir-opt-level=0`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- The main risk is accidental diagnostic drift: small parser, resolver, or lint changes can require updating expected UI output.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: -Z unpretty=stable-mir --crate-type lib -C panic=abort -Zmir-opt-level=0`, `check-pass`, `only-64bit`, `edition: 2024`, `needs-unwind unwind edges are different with panic=abort`.
- Inline diagnostic expectation markers: 0.
- Source size: 12 line(s), 283 byte(s), from the listed file only.
