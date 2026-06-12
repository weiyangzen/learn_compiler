# Research: sources/llvm-project/offload/include/OpenMP/OMPT/Interface.h

## Purpose
This header declares the high-level OMPT target callback dispatch interface used around data operations, target regions, and kernel launches.

## Important APIs and Data Structures
When `OMPT_SUPPORT` is enabled, it defines `Interface`, `InterfaceRAII`, `ReturnAddressSetterRAII`, thread-local `RegionInterface`, and thread-local `ReturnAddress`. `Interface` provides begin/end methods for alloc, submit, delete, retrieve, associate/disassociate, target data enter/exit/update, target, and target submit operations.

## Control Flow
Callers obtain paired callbacks through templated `getCallbacks()` overloads keyed by OMPT enum values. `InterfaceRAII` invokes the begin callback in its constructor and the end callback in its destructor if OMPT is initialized. `ReturnAddressSetterRAII` records a return address only for the outermost runtime entry.

## Dependencies
It depends on `Callback.h`, `omp-tools.h`, LLVM error handling, tuple/function utilities, and OMPT enum definitions. Without OMPT support, `OMPT_IF_BUILT` and return-address support collapse to no-ops.

## Integration Points
Target runtime entry points and data transfer paths use this interface for OMPT correlation ids and callback boundaries. It bridges runtime operations to tooling callbacks with consistent begin/end scope handling.

## Risks
Template dispatch uses `llvm_unreachable` for unhandled enum values, so adding OMPT operation kinds requires updating these overloads. Thread-local state must be maintained correctly across nested runtime calls.

## Test and Build Signals
OMPT target tests should observe correct begin/end event pairs and correlation ids. Non-OMPT builds should validate that instrumentation sites remain compilable through the no-op macros.
