# Research: sources/rust/tests/run-make/windows-gnu-corrupt-drective/main.rs

## Purpose
- Support source for the run-make `windows-gnu-corrupt-drective` test, compiled or inspected by the local `rmake.rs` driver.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/windows-gnu-corrupt-drective/main.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 6 source lines.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- The surrounding harness compiles this file; any `main`, exported item, or library item supplies observable behavior for the test.

## Dependencies
- attribute `#[deny(linker_info)]`
- test directive `//@ only-windows-gnu`
- test directive `//@ build-fail`
- test directive `//@ compile-flags: -C linker={{src-base}}/linking/auxiliary/fake-linker.ps1`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/windows-gnu-corrupt-drective`.
- Referenced by the sibling `rmake.rs` driver or by compiler arguments in this test directory.
- path category `run-make`
- path category `windows-gnu-corrupt-drective`

## Risks
- Windows-specific behavior can vary by target triple, linker flavor, registry-discovered tools, and platform libraries.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ only-windows-gnu`
- directive `//@ build-fail`
- directive `//@ compile-flags: -C linker={{src-base}}/linking/auxiliary/fake-linker.ps1`
