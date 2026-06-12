# Research: sources/rust/tests/codegen-llvm/cross-crate-inlining/auxiliary/always.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for inlining/linkage behavior. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: This function *looks* like it contains a call, but that call will be optimized out by MIR optimizations. This function contains a call, even after MIR optimizations. It is only eligible for cross-crate-inlining with "always".

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 -Zcross-crate-inline-threshold=always`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `leaf_fn`, function `stem_fn`, function `inner`.

## Control flow
- The test is mostly straight-line declarations and assertions; control flow is observed through the emitted LLVM IR patterns.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Participates in an auxiliary-crate scenario; sibling files and `aux-build` directives define the cross-crate inputs.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- As an auxiliary crate, it supports a neighboring primary test and may not contain its own FileCheck oracle.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 -Zcross-crate-inline-threshold=always.
- No direct `CHECK` assertions were found in this file; it likely serves as an auxiliary crate or smoke input for another compiletest case.
- Source size: 20 line(s); report generated for work item `group_007209` using only the listed source file.
