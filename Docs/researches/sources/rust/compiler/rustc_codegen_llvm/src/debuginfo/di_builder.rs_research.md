# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/di_builder.rs

## Purpose

This file provides a small ownership and helper layer around LLVM's `DIBuilder`. It centralizes construction, disposal, and a few safe-ish wrapper methods used by the rest of LLVM debuginfo generation.

## Important APIs/Data Structures

`DIBuilderBox` owns a non-null raw pointer to `DIBuilder`. `new` calls `LLVMCreateDIBuilder`, `as_ref` exposes a borrowed builder, and `Drop` disposes the builder with `LLVMDisposeDIBuilder`.

`DIBuilderExt` is an extension trait implemented for `&DIBuilder`. It exposes `create_expression` for `DIExpression` construction and `create_static_variable` for creating and attaching `DIGlobalVariableExpression` metadata to an LLVM global.

## Control Flow

The debug context constructs a `DIBuilderBox` when a codegen unit debug context is created. All downstream debuginfo modules borrow the builder through `DIB(cx)` or `builder.as_ref()`.

`create_static_variable` computes alignment in bits, creates an empty DI expression because LLVM's global-variable API expects a non-null expression, calls `LLVMDIBuilderCreateGlobalVariableExpression`, and attaches the resulting metadata to the given LLVM value via `LLVMGlobalSetMetadata` with `MD_dbg`.

## Dependencies

The file depends on LLVM FFI bindings, `rustc_abi::Align`, libc integer types, and the local `ToLlvmBool` conversion helper.

## Integration Points

`CodegenUnitDebugContext` owns `DIBuilderBox`. `metadata.rs` and vtable/global emission use `DIBuilderExt::create_static_variable`; variable and scope code uses the underlying builder for DI node construction.

## Risks

The wrapper assumes LLVM returns a valid non-null builder and unwraps the pointer. Incorrect lifetime handling would be severe, but ownership is intentionally simple: one builder per debug context, disposed at drop. Passing a null expression to LLVM global-variable creation is explicitly avoided.

## Test/Build Signals

Successful debuginfo-enabled compilation without leaks or crashes is the main signal. Static globals and vtables should carry `!dbg` metadata, and DIBuilder finalization should happen after all metadata creation.
