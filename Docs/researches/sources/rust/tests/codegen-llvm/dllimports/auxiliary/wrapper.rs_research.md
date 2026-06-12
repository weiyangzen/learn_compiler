# Research: sources/rust/tests/codegen-llvm/dllimports/auxiliary/wrapper.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, Windows dllimport linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior.

## Important APIs/data structures
- Compiletest directives: `no-prefer-dynamic`.
- Crate attributes: `crate_type = "rlib"`.
- Declared Rust items: function `dylib_func2`, function `static_func2`, constant/static `dylib_global2`, constant/static `static_global2`.
- Foreign ABI declarations: extern "C" `dylib_func2`, extern "C" `static_func2`.

## Control flow
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Participates in an auxiliary-crate scenario; sibling files and `aux-build` directives define the cross-crate inputs.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- As an auxiliary crate, it supports a neighboring primary test and may not contain its own FileCheck oracle.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: no-prefer-dynamic.
- No direct `CHECK` assertions were found in this file; it likely serves as an auxiliary crate or smoke input for another compiletest case.
- Source size: 14 line(s); report generated for work item `group_007209` using only the listed source file.
