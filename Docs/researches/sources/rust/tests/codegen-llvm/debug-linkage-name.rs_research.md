# Research: sources/rust/tests/codegen-llvm/debug-linkage-name.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, debug information emission, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Verifies that linkage name is omitted when it is the same as variable / function name.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C no-prepopulate-passes -Copt-level=0`, `compile-flags: -C debuginfo=2 -Copt-level=0`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `e`, function `f`, function `g`, constant/static `A`, constant/static `B`, constant/static `C`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 18 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C no-prepopulate-passes -Copt-level=0; compile-flags: -C debuginfo=2 -Copt-level=0.
- Representative FileCheck signals: `!DIGlobalVariable(name: "A",`; `!DIGlobalVariable(name: "B",`; `!DIGlobalVariable(name: "C",`; `!DISubprogram(name: "e",`; `!DISubprogram(name: "f",`.
- Source size: 42 line(s); report generated for work item `group_007209` using only the listed source file.
