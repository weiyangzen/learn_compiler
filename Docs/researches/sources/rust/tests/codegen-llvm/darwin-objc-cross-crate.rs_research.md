# Research: sources/rust/tests/codegen-llvm/darwin-objc-cross-crate.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for Darwin Objective-C ABI metadata, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Test that Objective-C class and selector references inlined across crates get defined in this CGU but non-inline references don't.

## Important APIs/data structures
- Compiletest directives: `aux-build: darwin_objc_aux.rs`, `revisions: x86_64_macos aarch64_macos`, `[x86_64_macos] only-x86_64-apple-darwin`, `[aarch64_macos] only-aarch64-apple-darwin`.
- Crate attributes: `crate_type = "lib"`, `feature(darwin_objc)`.
- Use declarations and external crate links: `use std::os::darwin::objc`, `extern crate darwin_objc_aux as aux`.
- Declared Rust items: function `get_object_class`, function `get_alloc_selector`, function `get_string_class`, function `get_init_selector`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Participates in an auxiliary-crate scenario; sibling files and `aux-build` directives define the cross-crate inputs.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 16 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.

## Test/build signals
- Compiletest metadata: aux-build: darwin_objc_aux.rs; revisions: x86_64_macos aarch64_macos; [x86_64_macos] only-x86_64-apple-darwin; [aarch64_macos] only-aarch64-apple-darwin.
- Representative FileCheck signals: `@"OBJC_CLASS_$_NSObject" = external global %struct._class_t`; `@"OBJC_CLASSLIST_REFERENCES_$_.{{[0-9]+}}" = internal global ptr @"OBJC_CLASS_$_NSObject", section "__DATA,__o...`; `@OBJC_METH_VAR_NAME_.{{[0-9]+}} = private unnamed_addr constant [6 x i8] c"alloc\00", section "__TEXT,__objc_m...`; `@OBJC_SELECTOR_REFERENCES_.{{[0-9]+}} = internal externally_initialized global ptr @OBJC_METH_VAR_NAME_.{{[0-9...`; `@"OBJC_CLASS_$_NSString" = external global %struct._class_t`.
- Source size: 58 line(s); report generated for work item `group_007209` using only the listed source file.
