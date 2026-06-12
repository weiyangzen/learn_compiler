# Research: sources/rust/tests/run-make/windows-safeseh/rmake.rs

## Purpose
- Run-make harness script for the `windows-safeseh` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/windows-safeseh/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 15 source lines.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- uses `rustc(...)`
- uses `run(...)`
- uses `input(...)`
- uses `link_arg(...)`
- `rustc().input("foo.rs").linker("rust-lld").run();`
- `rustc().input("baz.rs").run();`
- `rustc().input("bar.rs").linker("rust-lld").link_arg("/WHOLEARCHIVE:libbaz.rlib").run();`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use run_make_support::rustc;`
- test directive `//@ only-x86_64-pc-windows-msvc`
- test directive `//@ needs-rust-lld`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/windows-safeseh`.
- path category `run-make`
- path category `windows-safeseh`

## Risks
- Windows-specific behavior can vary by target triple, linker flavor, registry-discovered tools, and platform libraries.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ only-x86_64-pc-windows-msvc`
- directive `//@ needs-rust-lld`
- pass/fail is driven by the run-make command sequence in `main`
