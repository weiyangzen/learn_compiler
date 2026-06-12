# Research: sources/llvm-project/mlir/test/Conversion/MathToXeVM/lit.local.cfg

Purpose
This lit local configuration gates MathToXeVM tests that require a SPIR-V-capable XeVM backend.

Important APIs/data structures
It defines `spirv_backend_tests` and mutates `config.excludes` based on `config.run_xevm_tests`.

Control flow
The file lists `native-spirv-builtins.mlir` as a backend-dependent test, then excludes it when XeVM tests are disabled.

Dependencies
It depends on lit's `config` object and the parent lit site setting `run_xevm_tests`.

Integration points
The file keeps a conversion test directory usable on builds that do not enable XeVM/SPIR-V backend execution.

Risks
New backend-only files must be added to the list or they may run on unsupported configurations.

Test/build signals
When `config.run_xevm_tests` is false, lit should report the listed file as excluded; when true, it remains eligible.
