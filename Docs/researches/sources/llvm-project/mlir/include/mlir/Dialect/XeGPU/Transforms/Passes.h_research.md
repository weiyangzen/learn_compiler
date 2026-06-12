# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/Transforms/Passes.h

## Purpose

`Passes.h` is the public C++ entry point for XeGPU transform pass declarations and registration.

## Important APIs and Data Structures

The header includes `mlir/Pass/Pass.h`, opens `mlir::xegpu`, defines `GEN_PASS_DECL` before including `Passes.h.inc`, and then defines `GEN_PASS_REGISTRATION` before including the same generated file again. This exposes generated factory declarations and registration functions for all passes in `Passes.td`.

## Control Flow

Clients include the header to construct or register XeGPU passes. The generated registration code makes the passes available to MLIR pass pipelines and command-line parsing.

## Dependencies

It depends on generated output from `Passes.td` and the MLIR pass framework. The real pass implementations live outside this header and must match generated declarations.

## Integration Points

This header is included by tools, libraries, and C API glue that need XeGPU passes such as subgroup distribution, layout propagation, workgroup-to-subgroup distribution, blocking, vector linearization, and peephole optimization.

## Risks

Generated include skew is the main risk. Any pass renamed in `Passes.td` must stay consistent with implementation factory names and pipeline registration usage.

## Test/Build Signals

Build signals include successful inclusion of `Passes.h.inc` and linking against pass implementations. Test signals include `mlir-opt` accepting XeGPU pass pipeline names and creating the expected pass instances.
