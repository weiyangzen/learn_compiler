# Research: sources/llvm-project/mlir/lib/Pass/PassManagerOptions.cpp

## Purpose
This file defines global command-line options that configure MLIR pass managers for crash reproducers, IR printing, pass statistics, and default timing.

## Important APIs/data structures
The central structure is the managed-static `PassManagerOptions`, containing LLVM `cl::opt` fields and `PassNameCLParser` instances. Public functions are `registerPassManagerCLOptions`, `applyPassManagerCLOptions`, and `applyDefaultTimingPassManagerCLOptions`.

## Control Flow
Registration forces construction of the option container. Applying options validates local reproducers and module-scope printing against multithreading, installs crash reproducer generation, enables statistics, and adds IR printing instrumentation based on before/after pass filters or all-pass flags. Default timing creates a `DefaultTimingManager`, applies timing command-line options, and transfers it to the pass manager.

## Dependencies
The file depends on pass, pass manager, pass registry, timing support, LLVM command-line parsing, and `ManagedStatic`.

## Integration Points
MLIR tools call these functions after creating a `PassManager` to honor common flags such as `--mlir-print-ir-after-all`, `--mlir-pass-statistics`, and `--mlir-pass-pipeline-crash-reproducer`. Pass-name filters rely on registry entries from `PassRegistry.cpp`.

## Risks
Options are global and managed-static, so construction order matters. Local reproducer and module-scope IR printing cannot be used with multithreading enabled. `printAfterFailure` deliberately sets an after-pass filter even when no specific after list is provided.

## Test/build signals
Tests should cover option registration, before/after pass filters, all-pass printing, file-tree printing, reproducer option validation under threading, statistics modes, and default timing behavior. Build signals require successful linkage with pass registry and timing support.
