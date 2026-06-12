# Research: sources/rust/tests/run-make/windows-gnu-corrupt-drective/fake-linker.rs

## Purpose
- Support source for the run-make `windows-gnu-corrupt-drective` test, compiled or inspected by the local `rmake.rs` driver.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/windows-gnu-corrupt-drective/fake-linker.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 8 source lines.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- The surrounding harness compiles this file; any `main`, exported item, or library item supplies observable behavior for the test.

## Dependencies
- test directive `// ignore-tidy-linelength`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/windows-gnu-corrupt-drective`.
- Referenced by the sibling `rmake.rs` driver or by compiler arguments in this test directory.
- path category `run-make`
- path category `windows-gnu-corrupt-drective`

## Risks
- Windows-specific behavior can vary by target triple, linker flavor, registry-discovered tools, and platform libraries.

## Test/Build Signals
- contains 1 compiletest/rustdoc directive
- directive `// ignore-tidy-linelength`
