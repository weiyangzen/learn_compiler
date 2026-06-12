# Research: sources/rust/compiler/rustc_codegen_cranelift/src/base.rs

## Purpose
`base.rs` owns code generation for a single Rust function. It turns monomorphized MIR into Cranelift IR, verifies it, defines it in the Cranelift module, emits optional CLIF/vcode files, and finalizes function debug information.

## Important APIs and Data Structures
- `CodegenedFunction` packages a generated Cranelift function, symbol metadata, comments, debug context, and inline assembly text.
- `codegen_fn` declares the function, constructs `FunctionCx`, runs MIR-to-CLIF lowering, finalizes constants, and verifies the result.
- `compile_fn` defines the generated function in the module, writes optimized IR/disassembly when requested, and finalizes debug info.
- `codegen_fn_body` traverses reachable MIR blocks and lowers terminators.
- `codegen_stmt` lowers MIR statements and rvalues.
- `codegen_place` and `codegen_operand` convert MIR places/operands into cg_clif `CPlace`/`CValue`.
- `codegen_panic_nounwind`, `codegen_unwind_terminate`, and `codegen_panic_inner` lower panic lang-item calls.

## Control Flow
`codegen_fn` obtains MIR and ABI information for an `Instance`, declares the function, precreates Cranelift blocks, initializes `FunctionCx`, and calls `codegen_fn_body`. The body path rejects uninhabited argument functions with a trap, emits ABI prelude setup, computes reachable blocks, and iterates each block. It lowers statements first, records debug locations/comments, then emits terminator-specific control flow for gotos, returns, assertions, switches, calls, inline asm, unwinding, unreachable blocks, and drops.

Statement lowering handles assignments, references, pointer casts/coercions, numeric casts, aggregate construction, repeats, discriminants, thread-local refs, and non-diverging intrinsics. Places are lowered by walking projections such as deref, field, index, constant index, subslice, and downcast. After generation, the function is sealed/finalized, constants are emitted, optional pre-optimization CLIF is written, and verifier errors are diagnosed with commented CLIF.

## Dependencies
This file depends on nearly every codegen subsystem in the listed slice: `abi`, `constant`, `debuginfo`, `cast`, `codegen_f16_f128`, `common::FunctionCx`, numeric lowering, discriminants, unsizing, vtables, inline asm, intrinsics, and Cranelift frontend/module APIs. It also relies on rustc MIR, layout, profiling, and diagnostic infrastructure.

## Integration Points
The backend driver calls `codegen_fn` and later `compile_fn`. `FunctionCx` created here is the shared context used by ABI, constants, casts, debug info, and value/place modules. Debug source locations are set before statements and terminators. `compile_fn` is where Cranelift module definition and debug-info finalization meet.

## Risks
This is high-blast-radius code. MIR terminator semantics, panic/unwind behavior, aggregate layout, pointer metadata, and casts must all match rustc expectations. Unsupported features include tail calls, inline asm labels/unwind, some coroutine remnants, and coverage statements. Reachability handling, immediate return optimization, and cold-block marking can affect correctness if applied incorrectly.

## Test/Build Signals
Broad compiler test suites are needed: MIR codegen, arithmetic/casts, panics, drops, dynamic dispatch, closures, inline asm, aggregate layout, references, slices, and debuginfo. Cranelift verifier failures, assertion panics, wrong runtime behavior, and object/link failures all point back into this path.
