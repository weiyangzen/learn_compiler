# Research: sources/rust/tests/codegen-llvm/fewer-names.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: YES-LABEL: define{{.*}}i32 @sum(i32{{.*}} %0, i32{{.*}} %1) YES-NEXT:    %3 = add i32 %1, %0 YES-NEXT:    ret i32 %3 NO-LABEL: define{{.*}}i32 @sum(i32{{.*}} %x, i32{{.*}} %y) NO-NEXT:  start: NO-NEXT:    %z = add i32 %y, %x NO-NEXT:    ret i32 %z

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Coverflow-checks=no -Copt-level=3`, `revisions: YES NO`, `[YES]compile-flags: -Zfewer-names=yes`, `[NO] compile-flags: -Zfewer-names=no`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `sum`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.

## Test/build signals
- Compiletest metadata: compile-flags: -Coverflow-checks=no -Copt-level=3; revisions: YES NO; [YES]compile-flags: -Zfewer-names=yes; [NO] compile-flags: -Zfewer-names=no.
- No direct `CHECK` assertions were found in this file; it likely serves as an auxiliary crate or smoke input for another compiletest case.
- Source size: 19 line(s); report generated for work item `group_007209` using only the listed source file.
