# Research: sources/rust/compiler/rustc_codegen_cranelift/src/constant.rs

## Purpose
This module lowers Rust constants, statics, promoted allocations, vtables, strings, and TLS references into Cranelift data/function references. It also defines queued anonymous/static allocations and handles relocation/provenance between allocations.

## Important APIs and Data Structures
- `ConstantCx` tracks pending `TodoItem`s and maps anonymous `AllocId`s to Cranelift `DataId`s.
- `TodoItem` distinguishes memory allocations from static definitions.
- `codegen_static` emits a static and returns its `DataId`.
- `codegen_tls_ref` lowers thread-local static references, using shims when required.
- `eval_mir_constant`, `codegen_constant_operand`, and `codegen_const_value` evaluate and lower MIR constants.
- `data_id_for_alloc_id`, `data_id_for_vtable`, `pointer_for_anonymous_str`, and `data_id_for_static` create/retrieve module data declarations.
- `define_all_allocs` drains the allocation queue and defines data contents plus relocations.
- `mir_operand_get_const_val` conservatively recovers compile-time scalar constants from MIR operands for intrinsic workarounds.

## Control Flow
Constant lowering evaluates monomorphized MIR constants and handles ZSTs, integer scalars, pointer scalars, indirect allocation-backed values, and slices. Pointer constants inspect their `GlobalAlloc`: memory allocations become data symbols, functions become function addresses, vtables become data IDs, TypeId values become immediate target-usize values, and statics become symbol or TLS values. Referenced allocations are queued in `ConstantCx`.

Finalization repeatedly pops todo items, declares or retrieves data IDs, sets alignment/section/used metadata, copies allocation bytes, and walks pointer provenance entries to emit function or data relocations. Static declarations handle import/preemptible linkage, external weak references, thread-local flags, and Darwin `link_section` parsing.

## Dependencies
The file depends on rustc const-eval allocation APIs, MIR constant APIs, codegen function attributes, Cranelift `DataDescription`/`DataId`, local ABI function import, vtable allocation, and layout/type helpers from the prelude.

## Integration Points
`FunctionCx` owns a `ConstantCx` that is finalized by `base::codegen_fn`. Static codegen paths call `codegen_static`. Panic generation uses `pointer_for_anonymous_str`. TLS MIR rvalues call `codegen_tls_ref`. Debug info for statics can consume the `DataId` emitted here.

## Risks
Pointer provenance and relocation handling are correctness-critical. TLS references inside constant allocations are rejected. External weak/import linkage creates helper globals and must avoid duplicate-definition failures. Darwin section parsing has strict validation. The intrinsic constant recovery helper is intentionally a hack and conservative, but missed cases can break vendor intrinsics.

## Test/Build Signals
Tests should cover scalar constants, promoted allocations, string constants, vtables, function pointers, statics with linkage attributes, thread-local statics, external weak statics, `link_section`, and constants containing relocations. Linker errors, duplicate data definitions, wrong addresses, and const-eval misses are primary signals.
