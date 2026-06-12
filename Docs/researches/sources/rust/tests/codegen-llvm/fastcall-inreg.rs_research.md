# Research: sources/rust/tests/codegen-llvm/fastcall-inreg.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for constant emission and optimization, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Checks if the "fastcall" calling convention marks function arguments as "inreg" like the C/C++ compilers for the platforms. x86 only.

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `compile-flags: --target i686-unknown-linux-gnu -Cno-prepopulate-passes -Copt-level=3`, `needs-llvm-components: x86`.
- Crate attributes: `crate_type = "lib"`, `no_core`, `feature(no_core, lang_items)`.
- Use declarations and external crate links: `extern crate minicore`, `use minicore::*`.
- Declared Rust items: function `f1`, function `f2`, function `f3`, function `f4`, function `f5`, function `f6`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 6 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: add-minicore; compile-flags: --target i686-unknown-linux-gnu -Cno-prepopulate-passes -Copt-level=3; needs-llvm-components: x86.
- Representative FileCheck signals: `@f1(i32 inreg noundef %_1, i32 inreg noundef %_2, i32 noundef %_3)`; `@f2(ptr inreg noundef %_1, ptr inreg noundef %_2, ptr noundef %_3)`; `@f3(float noundef %_1, i32 inreg noundef %_2, i32 inreg noundef %_3, i32 noundef %_4)`; `@f4(i32 inreg noundef %_1, float noundef %_2, i32 inreg noundef %_3, i32 noundef %_4)`; `@f5(i64 noundef %_1, i32 noundef %_2)`.
- Source size: 40 line(s); report generated for work item `group_007209` using only the listed source file.
