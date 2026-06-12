# Research: sources/rust/tests/ui/rustc_public-ir-print/operands.rs
## Purpose
This listed file exercises rustc public IR printing output stability for `operands`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `operands`
- struct `Dummy`
- enum `Ctors`
- fn `more_operands`
- fn `closures`

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- Notable library paths referenced: `std::mem`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z unpretty=stable-mir --crate-type lib -C panic=abort -Zmir-opt-level=0`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- The main risk is accidental diagnostic drift: small parser, resolver, or lint changes can require updating expected UI output.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: -Z unpretty=stable-mir --crate-type lib -C panic=abort -Zmir-opt-level=0`, `check-pass`, `only-x86_64`, `needs-unwind unwind edges are different with panic=abort`, `Check how stable mir pretty printer prints different operands and abort strategy.`.
- Inline diagnostic expectation markers: 0.
- Platform/configuration tokens seen in source: `x86_64`.
- Source size: 48 line(s), 1250 byte(s), from the listed file only.
