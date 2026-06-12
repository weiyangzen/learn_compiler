# Research: sources/rust/compiler/rustc_codegen_gcc/src/abi.rs

## Purpose

`abi.rs` maps rustc ABI descriptions into libgccjit function and value types. It handles argument passing modes, return modes, register/cast target types, byval/on-stack arguments, variadics, and selected calling-convention attributes.

## Important APIs and Data Structures

- `AbiBuilderMethods for Builder` implements `get_param()` with special handling for on-stack parameters.
- `GccType` converts `Reg` and `CastTarget` to GCC types.
- `FnAbiGcc` stores return type, argument types, variadic flag, on-stack parameter indices, and optional function attributes.
- `FnAbiGccExt` adds `gcc_type()`, `ptr_to_gcc_type()`, and, with `master`, `gcc_cconv()`.
- `conv_to_fn_attribute()` maps rustc canonical ABIs to GCC attributes when supported.

## Control Flow

`FnAbi::gcc_type()` first determines whether returns are ignored, direct, pair, cast, or indirect. Indirect returns become hidden pointer arguments. It then walks formal arguments and lowers each `PassMode`: ignored args are skipped, pairs become two arguments, casts may add padding, indirect byval arguments are tracked as on-stack, indirect pointer arguments become pointers, and wide indirect metadata is split into two pointer components. Optional master-feature code applies restrict/non-null attributes and calling convention attributes.

## Dependencies

The file depends on `gccjit`, rustc ABI/layout/callconv types, `Builder`, `CodegenCx`, and `LayoutGccExt`. Additional calling-convention support is gated by the `master` feature.

## Integration Points

Function declaration, call emission, and function pointer type creation use this mapping throughout the backend. `Builder::get_param()` relies on `on_stack_function_params` recorded from this file's ABI lowering.

## Risks

ABI mismatches are high impact: wrong argument splitting, on-stack handling, cast struct layout, or calling convention attributes can silently corrupt calls. Several conventions are unsupported or deliberately return `None`, and Swift/GPU unsupported combinations panic. Attribute application differs between master and non-master builds.

## Test and Build Signals

Signals include ABI-focused examples, rustc run/pass tests, abi-cafe runs, correct byval pair behavior in `std_example.rs`, and successful cross-target builds for conventions covered by `conv_to_fn_attribute()`.
