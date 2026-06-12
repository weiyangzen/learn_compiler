# Research: sources/llvm-project/mlir/lib/Pass/PassDetail.h

## Purpose
This private header declares internal pass-manager implementation types shared across the pass infrastructure source files.

## Important APIs/data structures
The main declarations are `detail::OpToOpPassAdaptor` and `detail::PassCrashReproducerGenerator`. `OpToOpPassAdaptor` derives from `PassWrapper<..., OperationPass<>>` and owns nested `OpPassManager` collections plus async executor clones. `PassCrashReproducerGenerator` owns an opaque `Impl`.

## Control Flow
The header declares adaptor entry points for synchronous/asynchronous execution, pipeline execution, adaptor merging, dependent dialect collection, and retrieving nested/parallel pass managers. It also declares crash reproducer initialization, finalization, per-pass context preparation, and cleanup.

## Dependencies
It includes MLIR action, pass, pass manager headers, LLVM `ArrayRef`, and `FormatVariadic`. It relies on implementation details in `Pass.cpp`, `PassCrashRecovery.cpp`, and friends.

## Integration Points
`Pass.cpp` uses `OpToOpPassAdaptor` to implement nested operation pipelines. `IRPrinting.cpp`, `PassStatistics.cpp`, and `PassTiming.cpp` identify adaptor passes to adjust instrumentation behavior. `PassCrashRecovery.cpp` implements the crash reproducer generator declared here.

## Risks
This header is private but central: signature changes require coordinated edits across pass infrastructure files. The friend relationship with `PassManager` exposes `runPipeline` for top-level execution. Async executor storage must stay aligned with adaptor statistics merging.

## Test/build signals
Compilation of `MLIRPass` is the primary signal that declarations and definitions agree. Behavioral tests for nested pass pipelines, async execution, crash reproducers, timing, statistics, and IR printing exercise the declarations indirectly.
