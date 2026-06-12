# Research: sources/llvm-project/mlir/test/Examples/NVGPU/lit.local.cfg

Purpose
This lit config enables NVGPU examples only on builds that can both run CUDA and use Python bindings.

Important APIs/data structures
It reads `config.enable_cuda_runner` and `config.enable_bindings_python`, setting `config.unsupported`.

Control flow
The directory starts supported, then is marked unsupported if either required feature is absent.

Dependencies
It depends on parent lit configuration exposing CUDA runner and Python binding booleans.

Integration points
It gates the NVDSL chapter examples, which require Python-authored IR and CUDA runtime execution or IR dumping.

Risks
The examples also have SM90-specific branches, so this directory-level gate is necessary but not a full hardware capability description.

Test/build signals
Lit should skip the whole directory when CUDA runner or Python bindings are disabled.
