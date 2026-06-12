# Research: sources/rust/tests/ui/rustc_public-ir-print/basic_function.rs
## Purpose
This listed file exercises rustc public IR printing output stability for `basic-function`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `foo`
- fn `bar`
- fn `demux`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z unpretty=stable-mir -Zmir-opt-level=0`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- The main risk is accidental diagnostic drift: small parser, resolver, or lint changes can require updating expected UI output.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: -Z unpretty=stable-mir -Zmir-opt-level=0`, `check-pass`, `only-x86_64`, `needs-unwind unwind edges are different with panic=abort`.
- Inline diagnostic expectation markers: 0.
- Platform/configuration tokens seen in source: `x86_64`.
- Source size: 25 line(s), 439 byte(s), from the listed file only.
