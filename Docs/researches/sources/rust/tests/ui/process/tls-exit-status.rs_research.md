# Research: sources/rust/tests/ui/process/tls-exit-status.rs
## Purpose
This file is a process and std::process UI/runtime test for `tls exit status`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion, environment mutation/inspection.
- Primary callable bodies include: `main`.
- The control path deliberately reaches an error, panic, or explicit exit condition to test emitted status/diagnostics.

## Dependencies
- imports `use std::env;`
- compiletest directive `//@ needs-subprocess`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Process and environment tests can be sensitive to host OS behavior, inherited descriptors, locale, or test harness isolation.

## Test/Build Signals
- Directive signal: `//@ run-fail`
- Directive signal: `//@ error-pattern:nonzero`
- Directive signal: `//@ exec-env:RUST_NEWRT=1`
- Directive signal: `//@ needs-subprocess`
- Source size: 11 lines; non-comment Rust tokens are present in this listed file only.
