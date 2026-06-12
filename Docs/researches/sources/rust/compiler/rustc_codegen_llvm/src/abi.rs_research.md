# Research: sources/rust/compiler/rustc_codegen_llvm/src/abi.rs

## Purpose

`abi.rs` implements LLVM backend ABI lowering for function signatures, argument passing, attributes, callsites, and calling conventions. It translates rustc `FnAbi`/`ArgAbi` descriptions into LLVM types, LLVM argument storage, and LLVM attributes.

## Important APIs/Data Structures

Important APIs and structures include `ArgAttributesExt`, `LlvmType` for `Reg` and `CastTarget`, `ArgAbiExt`, `ArgAbiBuilderMethods` for `Builder`, `FnAbiLlvmExt`, `AbiBuilderMethods`, and `to_llvm_calling_convention`. Data structures include `ArgAttributes`, `PassMode`, `BackendRepr`, `CastTarget`, `FnAbi`, LLVM `AttributePlace`, and small attribute vectors.

## Control Flow

The file builds function types by walking return and argument `PassMode`s: ignore, direct, pair, cast, and indirect modes each add return or parameter LLVM types. Attribute application repeats the same ABI walk for declarations and callsites, adding ABI-affecting, optimization, capture, range, sret, byval, no-return, no-unwind, and target-specific attributes. The final section maps Rust canonical ABIs to LLVM calling convention constants.

## Dependencies

Dependencies include rustc ABI/layout/callconv types, rustc_codegen_ssa builder traits and memory flags, rustc session target config, local LLVM FFI wrappers, `attributes`, `builder`, `context`, and `type_of` helpers, plus `libc::c_uint` and `smallvec`.

## Integration Points

This file is a central integration point between rustc's target-independent ABI model and LLVM IR generation. Other LLVM backend modules call these extensions when declaring functions, emitting calls, storing incoming args, and setting target calling conventions.

## Risks

Risks include parameter index drift between function type construction and attribute/call lowering, missing attributes that affect ABI, target-specific calling convention mismatches, incorrect range metadata, and unsized or scalar-pair argument handling bugs. Because LLVM verifies many attributes, mistakes can be hard build failures.

## Test/Build Signals

Signals include successful LLVM backend builds, ABI/codegen tests for extern ABIs, struct returns, byval/sret, scalar pairs, C variadics, interrupts, GPU kernels, ARM CMSE, and runtime tests that cross Rust/C boundaries.
