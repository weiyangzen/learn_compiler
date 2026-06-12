# Research: sources/rust/tests/codegen-llvm/darwin-no-objc.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for Darwin Objective-C ABI metadata, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Test that we don't generate Objective-C definitions or image info unnecessarily.

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `revisions: i686_apple_darwin`, `[i686_apple_darwin] compile-flags: --target i686-apple-darwin`, `[i686_apple_darwin] needs-llvm-components: x86`, `revisions: x86_64_macos`, `[x86_64_macos] compile-flags: --target x86_64-apple-darwin`, `[x86_64_macos] needs-llvm-components: x86`, `revisions: aarch64_macos``, plus 17 more directive(s).
- Crate attributes: `crate_type = "lib"`, `feature(no_core, lang_items)`, `no_core`.
- Use declarations and external crate links: `extern crate minicore`, `use minicore::*`.
- Declared Rust items: function `foo`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 13 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: add-minicore; revisions: i686_apple_darwin; [i686_apple_darwin] compile-flags: --target i686-apple-darwin; [i686_apple_darwin] needs-llvm-components: x86; revisions: x86_64_macos; [x86_64_macos] compile-flags: --target x86_64-apple-darwin; [x86_64_macos] needs-llvm-components: x86; plus 18 more.
- Representative FileCheck signals: `@OBJC_CLASS_NAME_`; `@"OBJC_CLASS_$_{{[0-9A-Z_a-z]+}}"`; `@"OBJC_CLASSLIST_REFERENCES_$_.{{[0-9]+}}"`; `@OBJC_METH_VAR_NAME_`; `@OBJC_SELECTOR_REFERENCES_`.
- Source size: 52 line(s); report generated for work item `group_007209` using only the listed source file.
