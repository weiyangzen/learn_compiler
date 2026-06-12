# Research: sources/rust/tests/ui/print-request/supported-crate-types.rs

## Purpose
This print-request UI test is a smoke test for `rustc --print=supported-crate-types` under unstable options. It verifies that rustc can report newline-delimited crate types for a few representative targets without compiling ordinary Rust items.

## Important APIs/Data Structures
- Compiletest revisions: `wasm`, `musl`, and `linux`.
- Print API under test: `--print=supported-crate-types`.
- Target triples: `wasm32-unknown-unknown`, `x86_64-unknown-linux-musl`, and `x86_64-unknown-linux-gnu`.
- Required backend components: `webassembly` for the wasm revision and `x86` for the Linux-family revisions.
- The source defines no Rust functions, types, constants, or modules; its behavior is entirely driven by compiletest directives.

## Control Flow
Compiletest runs the same source once per revision. Each revision invokes rustc with `-Zunstable-options`, a target triple, and `--print=supported-crate-types`; rustc exits after printing target-supported crate types instead of type-checking user code. The global `check-pass` expectation means each applicable invocation should complete successfully, while revision-specific `ignore-backends` and `needs-llvm-components` directives prune unsupported configurations.

## Dependencies
The file depends on compiletest directive parsing, rustc's unstable print-request plumbing, target specification loading for the three triples, and LLVM backend availability for WebAssembly or x86. It also depends on host/target filtering through `ignore-musl`, because musl host linkage behavior can change the supported crate-type set.

## Integration Points
This test integrates with the Rust UI test suite's print-request coverage and with rustc target metadata that decides which crate types each target supports. It also touches backend selection policy by excluding the GCC backend for the wasm and musl revisions, where the required print behavior or target support is not covered by that backend.

## Risks
The main risk is drift between target specifications and the expected stdout files for each revision. Changes to static versus dynamic linkage, crate-type support, backend availability, or unstable `--print` behavior can make this directive-only test fail even though no Rust source items changed. The musl comment highlights a host-sensitive edge where linkage mode affects the output set.

## Test/Build Signals
- Found 11 compiletest directive(s), including `//@ revisions: wasm musl linux`.
- No inline `//~` diagnostics were found; pass/fail depends on successful print-request execution and matching UI stdout expectations for the active revisions.
- The test is expected to type-check successfully without codegen/run requirements.
- Targeted validation command: `./x.py test sources/rust/tests/ui/print-request/supported-crate-types.rs` (or the corresponding UI-test shard in the Rust test harness).
