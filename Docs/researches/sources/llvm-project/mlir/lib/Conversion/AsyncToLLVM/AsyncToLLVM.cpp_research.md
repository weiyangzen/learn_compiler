# Research: sources/llvm-project/mlir/lib/Conversion/AsyncToLLVM/AsyncToLLVM.cpp

## Purpose
Implements the `convert-async-to-llvm` lowering for MLIR Async dialect runtime and coroutine operations. The file maps async tokens, values, groups, coroutine states, and handles onto LLVM-compatible runtime representations and emits declarations/calls for the MLIR async runtime C API plus LLVM coroutine intrinsics.

## Important APIs/data structures
`AsyncAPI` centralizes runtime function signatures and the opaque pointer/token runtime types. `AsyncRuntimeTypeConverter` maps `async.token`, `async.group`, `async.value`, and coroutine helper types to opaque LLVM pointer or LLVM token types and uses unrealized casts for materialization. The conversion pattern set includes coroutine patterns (`CoroIdOpConversion`, `CoroBeginOpConversion`, `CoroSuspendOpConversion`, etc.), runtime API patterns (`RuntimeCreateOpLowering`, `RuntimeAwaitOpLowering`, `RuntimeStoreOpLowering`, etc.), ref-count patterns, and structural type conversion helpers for `async.execute`, `async.await`, and `async.yield`.

## Control Flow
The pass adds runtime declarations to the module, constructs both an async-only type converter and an `LLVMTypeConverter`, registers function/call/return conversions, runtime operation conversions, and coroutine intrinsic conversions, then applies a partial conversion with Async dialect illegal. Coroutine suspend lowers to `llvm.coro.suspend` followed by an LLVM switch to suspend, resume, or cleanup destinations. Runtime await/resume paths may lazily add a private `__resume` function that wraps `llvm.coro.resume`.

## Dependencies
Depends on Async, Func, Arith, LLVM dialects, FuncToLLVM conversion utilities, LLVM common pattern/type conversion support, function call utilities, and dialect conversion.

## Integration Points
The pass is generated from `Passes.h.inc` and participates in async lowering pipelines before or during LLVM conversion. `populateAsyncStructuralTypeConversionsAndLegality` is a reusable hook for converting payload types while leaving async structure in place.

## Risks
Runtime function signatures must match the external async runtime exactly. Coroutine allocation/freeing and suspend switch semantics are sensitive to LLVM intrinsic contracts. Async value storage relies on converted payload type size and opaque pointer loads/stores; mismatched type conversion can produce invalid memory accesses. The delayed `__resume` declaration exists because it has known compile constraints around optimization settings.

## Test/build signals
Build coverage comes through the `MLIRAsyncToLLVM` target. Tests should exercise async runtime create/load/store/await/ref-count operations, coroutine begin/suspend/end/free paths, async type conversion in function signatures and calls, and failure cases for unsupported payload conversion.
