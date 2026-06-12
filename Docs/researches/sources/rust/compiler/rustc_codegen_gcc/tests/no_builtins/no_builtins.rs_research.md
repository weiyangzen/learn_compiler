# Research: sources/rust/compiler/rustc_codegen_gcc/tests/no_builtins/no_builtins.rs

## Purpose

`no_builtins.rs` tests compilation behavior when compiler builtins are not implicitly available. It provides a narrow crate for checking whether generated code accidentally depends on missing runtime helper symbols.

## Important APIs/Data Structures

The important APIs are the crate-level attributes and functions in the file, plus any arithmetic or intrinsic operations chosen to require or avoid compiler-builtins support.

## Control Flow

The test is compiled with backend flags selected by the surrounding no-builtins test workflow. Its control flow is deliberately small so link or symbol failures can be attributed to builtins handling rather than application logic.

## Dependencies

Dependencies are rustc_codegen_gcc, the selected sysroot/runtime libraries, and the build mode used by the no-builtins test. The file avoids broad project dependencies.

## Integration Points

It integrates with the backend's runtime support checks by contrasting behavior against `with_builtins.rs` in the same directory.

## Risks

Risks include target-specific lowering where an operation requires a helper on one architecture but not another, and false confidence if the optimizer removes the operation being tested.

## Test/Build Signals

Signals are successful or expected-failing compile/link outcomes under the no-builtins configuration, especially unresolved-symbol diagnostics or their absence.
