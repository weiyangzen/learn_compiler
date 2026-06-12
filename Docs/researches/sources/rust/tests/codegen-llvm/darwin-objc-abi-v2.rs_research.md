# Research: sources/rust/tests/codegen-llvm/darwin-objc-abi-v2.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, Darwin Objective-C ABI metadata, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Codegen should de-duplicate this class with the one from get_class above. Codegen should de-duplicate this selector with the one from get_selector above.

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `revisions: x86_64_macos`, `[x86_64_macos] compile-flags: --target x86_64-apple-darwin`, `[x86_64_macos] needs-llvm-components: x86`, `revisions: aarch64_macos`, `[aarch64_macos] compile-flags: --target aarch64-apple-darwin`, `[aarch64_macos] needs-llvm-components: aarch64`, `revisions: i386_ios``, plus 14 more directive(s).
- Crate attributes: `crate_type = "lib"`, `feature(no_core, lang_items, rustc_attrs)`, `no_core`.
- Use declarations and external crate links: `extern crate minicore`, `use minicore::*`.
- Declared Rust items: function `get_class`, function `get_class_again`, function `get_selector`, function `get_selector_again`, function `get_other_class`, function `get_other_selector`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 23 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: add-minicore; revisions: x86_64_macos; [x86_64_macos] compile-flags: --target x86_64-apple-darwin; [x86_64_macos] needs-llvm-components: x86; revisions: aarch64_macos; [aarch64_macos] compile-flags: --target aarch64-apple-darwin; [aarch64_macos] needs-llvm-components: aarch64; plus 15 more.
- Representative FileCheck signals: `@"OBJC_CLASS_$_MyClass" = external global %struct._class_t`; `@"OBJC_CLASSLIST_REFERENCES_$_.{{[0-9]+}}" = internal global ptr @"OBJC_CLASS_$_MyClass", section "__DATA,__ob...`; `@"OBJC_CLASS_$_MyClass"`; `@"OBJC_CLASSLIST_REFERENCES_$_`; `@OBJC_METH_VAR_NAME_.{{[0-9]+}} = private unnamed_addr constant [9 x i8] c"myMethod\00", section "__TEXT,__obj...`.
- Source size: 185 line(s); report generated for work item `group_007209` using only the listed source file.
