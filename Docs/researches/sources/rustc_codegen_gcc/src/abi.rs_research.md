# Research: sources/rustc_codegen_gcc/src/abi.rs

## Purpose
This module translates rustc ABI descriptions into gccjit types, function signatures, argument passing behavior, and selected calling-convention attributes for the GCC backend.

## Important APIs/Data Structures
`GccType` converts `Reg` and `CastTarget` into gccjit `Type`. `FnAbiGcc` stores return type, argument types, C variadic flag, on-stack parameter indices, and optional function attributes. `FnAbiGccExt` provides `gcc_type`, `ptr_to_gcc_type`, and under `feature="master"` `gcc_cconv`. `AbiBuilderMethods::get_param` handles byval/on-stack parameters by returning addresses.

## Control Flow
`FnAbi::gcc_type` builds argument type lists from rustc `PassMode`. Ignored arguments are skipped; direct and pair modes use immediate scalar types; cast mode may add padding and cast types; indirect returns become a leading pointer argument with void return; indirect arguments become pointers, byval stack values, or wide-pointer pairs for unsized metadata. On master builds, argument attributes can mark pointer types restrict and collect non-null argument indices into function attributes. `ptr_to_gcc_type` wraps the result in a gccjit function pointer type.

## Dependencies
It depends on gccjit types/attributes, rustc ABI/layout types, `LayoutGccExt`, `CodegenCx`, `Builder`, and rustc target calling convention enums. Master-only code depends on `rustc_session::config` and extended gccjit attributes.

## Integration Points
Function declaration, call generation, and inline backend code use these conversions to match Rust ABI rules in GCC IR. `Builder::get_param` relies on `on_stack_function_params` populated from `FnAbiGcc` to load byval arguments correctly.

## Risks
ABI mismatches are high-impact and can silently corrupt calls. Cast-target simplification and wide-pointer metadata splitting must match rustc/LLVM expectations. Several calling conventions return `None` because gccjit cannot express them, and vectorcall is explicitly unsupported. Attribute application is optimization-level dependent.

## Test/Build Signals
Signals include passing ABI-sensitive examples (`std_example`, `mini_core_hello_world`), upstream ABI/rustc tests, and the separate `abi-test` command. Failures often appear as wrong return values, crashes, or link/call-convention errors.
