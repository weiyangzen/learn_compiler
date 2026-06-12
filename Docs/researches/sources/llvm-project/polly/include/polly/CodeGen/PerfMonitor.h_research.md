# Research: sources/llvm-project/polly/include/polly/CodeGen/PerfMonitor.h

## Purpose
Declares `PerfMonitor`, which instruments generated SCoP code to measure cycles spent in SCoPs and report results at program exit.

## Important APIs/data structures
Defines `PerfMonitor` with `initialize`, `insertRegionStart`, and `insertRegionEnd`. Private members track module, builder, SCoP, support status, global counters, initialization flag, and helper functions for constructors, globals, `rdtscp`, `atexit`, and final reporting.

## Control flow
Initialization creates or finds globals/functions and registers reporting. Region start/end insert timing code around SCoP execution. Final reporting aggregates per-SCoP and total counters and prints at exit.

## Dependencies
Depends on Polly `IRBuilder`, `Scop`, LLVM `Module`, `Function`, `Instruction`, and x86 `llvm.x86.rdtscp` availability.

## Integration points
Activated by code-generation performance-monitoring options and used from Polly codegen to bracket optimized SCoP regions.

## Risks
Architecture support is limited, primarily x86 RDTSCP. Instrumentation changes IR and can perturb performance. Global constructor and `atexit` insertion must not conflict with existing module state.

## Test/build signals
Validated by IR generation tests for performance monitoring and runtime tests that confirm counters/reporting are emitted when supported.
