# Research: sources/llvm-project/mlir/lib/Conversion/SPIRVToLLVM/ConvertLaunchFuncToLLVMCalls.cpp

## Purpose
This file implements a pass that lowers host-side `gpu.launch_func` operations into LLVM dialect calls that emulate launching a SPIR-V kernel. It also rewrites host functions for LLVM lowering and renames SPIR-V entry points to avoid symbol collisions.

## Important APIs/data structures
Important helpers include `descriptorSetName`, `bindingName`, `calculateGlobalIndex`, `copy`, `createGlobalVariableWithBindName`, `getKernelGlobalVariables`, and `encodeKernelName`. `CopyInfo` records source, destination, and size for host-device copy-back. `GPULaunchLowering` handles `gpu::LaunchFuncOp`; `LowerHostCodeToLLVM` is the pass class.

## Control Flow
The pass erases `gpu.module` ops, marks host `func.func` ops for C-wrapper emission, creates an LLVM type converter, populates Arith, MemRef, Func, SPIR-V type, and launch lowering patterns, and applies partial conversion. The launch pattern finds the matching SPIR-V module, declares an LLVM kernel function, maps bound SPIR-V globals to kernel operands, creates/linkonce LLVM globals, copies memref storage into globals, replaces the launch with an LLVM call, and copies results back.

## Dependencies
Dependencies include GPU, SPIR-V, Func, LLVM, ArithToLLVM, FuncToLLVM, MemRefToLLVM, LLVM common lowering, SymbolTable, and dialect conversion.

## Integration Points
This pass bridges GPU-to-SPIR-V output with an LLVM host program for runner-style execution where kernel arguments are represented by SPIR-V globals decorated with descriptor set and binding attributes.

## Risks
The code assumes exactly one SPIR-V entry point per kernel module and ranked memref kernel operands. The viewed source contains a duplicated `std::string name =` line, which is a direct build risk in this checkout. Host/device behavior is emulated by global copies, so it is not a general GPU runtime lowering.

## Test/build signals
Tests should cover missing SPIR-V modules, multiple entry points, descriptor/binding global naming, memref byte-size copies, duplicate launches reusing globals, and symbol renaming. Compilation itself is an important signal because of the duplicated declaration noted above.
