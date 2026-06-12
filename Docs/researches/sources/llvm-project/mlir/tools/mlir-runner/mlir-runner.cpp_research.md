# Research: sources/llvm-project/mlir/tools/mlir-runner/mlir-runner.cpp

## Purpose
This file implements the `mlir-runner` executable, which translates MLIR to LLVM IR and executes it through the JIT runner. It also supports an option to link one nested module into the main LLVM module for SPIR-V CPU runner style tests.

## Important APIs/data structures
- `linkNestedModules` is a command-line option controlling nested module linking.
- `convertMLIRModule` is the custom `llvmModuleBuilder` callback.
- `translateModuleToLLVMIR` translates MLIR `ModuleOp` to `llvm::Module`.
- `llvm::Linker::linkModules` merges nested and main LLVM modules when requested.
- `JitRunnerConfig` carries the module-builder callback into `JitRunnerMain`.

## Control flow
`main` initializes LLVM native target support, registers all MLIR-to-LLVM IR translations in a dialect registry, configures the JIT runner to use `convertMLIRModule`, and invokes `JitRunnerMain`. The converter validates that the input op is a module, optionally requires exactly one nested module, translates and erases the nested module, translates the main module, and links the LLVM modules if requested.

## Dependencies
It depends on MLIR LLVM dialect, execution engine JIT runner, LLVM IR export, translation registration, LLVM native target initialization, and LLVM linker support.

## Integration points
This file is the command-line bridge between MLIR parsing/execution options handled by `JitRunnerMain` and LLVM module construction. The nested-module option supports specific SPIR-V CPU runner testing flows.

## Risks
`link-nested-modules` mutates the MLIR module by erasing the nested module after translating it. The option requires exactly one nested module and emits errors otherwise. The TODO notes that nested linking is a compatibility path rather than a preferred long-term host/device split.

## Test/build signals
Signals include successful native target initialization, successful MLIR-to-LLVM translation, JIT runner execution, and correct behavior of `--link-nested-modules` on modules with exactly one nested module.
