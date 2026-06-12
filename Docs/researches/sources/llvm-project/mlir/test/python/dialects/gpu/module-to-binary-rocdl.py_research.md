# Research: sources/llvm-project/mlir/test/python/dialects/gpu/module-to-binary-rocdl.py

## Purpose
This file validates GPU module-to-binary conversion for ROCDL targets through the Python pass-manager bindings. It checks both LLVM/offload and ISA/assembly outputs for AMDGPU-oriented GPU modules.

## Important APIs/data structures
The central APIs are `Module.parse`, `PassManager("any")`, `pm.add("gpu-module-to-binary{format=llvm}")`, and `pm.add("gpu-module-to-binary{format=isa}")`. The source IR uses `#rocdl.target`, `gpu.container_module`, `gpu.module`, and `llvm.func` with `gpu.kernel`.

## Control flow
The helper decorator creates a fresh context and location. Each test parses a module, runs the conversion pass, prints the transformed IR, and relies on FileCheck to confirm `gpu.binary` plus embedded `#gpu.object` attributes.

## Dependencies
The test is guarded by `REQUIRES: host-supports-amdgpu`. It depends on GPU pass registration, ROCDL target support, LLVM dialect parsing, and the Python IR/pass-manager bindings.

## Integration points
The test links target attributes on `gpu.module` to generated binary object attributes. The second test validates multiple ROCDL targets on one module and confirms that the pass can emit multiple assembly objects.

## Risks
Backend availability and assembly payloads are environment-dependent. The test intentionally uses regexes for object contents; failures are more likely around target attribute syntax, object list cardinality, or pass option spelling than around exact generated assembly.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output contains `gpu.binary @kernel_module1` with a ROCDL offload object and `gpu.binary @kernel_module2` with assembly objects for both `#rocdl.target<flags = {fast}>` and default `#rocdl.target`.
