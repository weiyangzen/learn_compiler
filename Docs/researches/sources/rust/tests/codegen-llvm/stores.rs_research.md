# Research: sources/rust/tests/codegen-llvm/stores.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `small_array_alignment`, `small_struct_alignment`; the file contains 10 FileCheck assertion lines centered on `small_array_alignment`, `void @llvm.memcpy.{{.*}}(ptr align 1 {{.+}}, ptr align 4 {{.+}}, i{{[0`, `small_struct_alignment`.

## Important APIs/Data Structures
- Named functions: `small_array_alignment`, `small_struct_alignment`.
- Exported `#[no_mangle]` entry points: `small_array_alignment`, `small_struct_alignment`.
- Types, aliases, traits, or unions defined locally: `Bytes`, `is`.
- Intrinsic or LLVM names referenced: `llvm.memcpy`.

## Control Flow
The file exposes focused entry points through `small_array_alignment`, `small_struct_alignment`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `small_array_alignment`, `void @llvm.memcpy.{{.*}}(ptr align 1 {{.+}}, ptr align 4 {{.+}}, i{{[0-9]+}} 4, i1 false)`, `small_struct_alignment`.

## Risks
the main maintenance risk is accidental codegen drift from optimizer, ABI, or library implementation changes.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`. FileCheck signal: 10 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
