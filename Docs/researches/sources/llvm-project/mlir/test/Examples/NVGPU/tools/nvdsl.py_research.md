# Research: sources/llvm-project/mlir/test/Examples/NVGPU/tools/nvdsl.py

Purpose
This module implements the NVDSL Python helper layer used by NVGPU examples to build, compile, and run MLIR GPU/NVGPU IR.

Important APIs/data structures
It defines `const`, `get_type_size`, `get_mlir_func_obj_ty`, `get_dynamic_shared_memory`, `get_mlir_ty`, `Mbarriers`, `TMA`, `Warpgroup`, `WGMMAType`, `WGMMAMatrix`, and decorators `NVDSL.mlir_gpu_launch` and `NVDSL.mlir_func`.

Control flow
The decorators create MLIR contexts/modules, infer argument types from Python/NumPy values, build `func.func` and `gpu.launch`, register arithmetic operator overloads for MLIR values, verify modules, optionally print IR, compile through `NvgpuCompiler`, convert runtime arguments to ctypes memref descriptors, and invoke the JIT.

Dependencies
It depends on MLIR Python IR/runtime/dialect bindings, NumPy, ctypes, environment variable `MLIR_NVDSL_PRINT_IR`, and `tools.nvgpucompiler`.

Integration points
This is the abstraction boundary between readable Python examples and generated NVGPU/Hopper IR.

Risks
Operator overload dispatch has a bug-shaped risk in integer RHS type checking because both checks inspect `lhs.type`. Shared memory offsets and barrier IDs are mutable object state.

Test/build signals
Consumers verify its behavior through chapter `PASS` lines or dumped IR for launch, TMA, mbarrier, and WGMMA operations.
