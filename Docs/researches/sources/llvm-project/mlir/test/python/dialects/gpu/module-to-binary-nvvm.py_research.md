# Research: sources/llvm-project/mlir/test/python/dialects/gpu/module-to-binary-nvvm.py

## Purpose
This test verifies the Python-visible `gpu-module-to-binary` pass path for NVVM targets. It confirms that GPU modules with `#nvvm.target` attributes are converted into `gpu.binary` operations and expose `gpu.ObjectAttr` contents correctly.

## Important APIs/data structures
Important APIs are `Module.parse`, `PassManager("any")`, `pm.add("gpu-module-to-binary{format=llvm}")`, `pm.add("gpu-module-to-binary{format=isa}")`, and `gpu.ObjectAttr`. The object fields under test are `target`, `format`, `object`, and `properties`.

## Control flow
Each decorated test parses a small MLIR module containing a `gpu.module` with an `llvm.func` kernel. The pass manager runs the binary conversion pass in either LLVM/offload format or ISA/assembly format. The transformed module is printed, then the first object attribute from the resulting `gpu.binary` is wrapped and inspected.

## Dependencies
The file requires `host-supports-nvptx`, MLIR IR bindings, GPU dialect bindings, registered GPU passes, and NVPTX code generation support in the host build.

## Integration points
It bridges parsed MLIR assembly, pass-manager execution, NVVM target attributes, GPU binary/object attributes, and Python enum wrapping via `gpu.CompilationTarget`.

## Risks
This test depends on host toolchain support and backend output text. Assembly bytes and timing/property fields can vary, so FileCheck uses regexes. Changes to object property population or target filtering could change the visible object list.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s` with `REQUIRES: host-supports-nvptx`. Expected output includes `gpu.binary @kernel_module1`, NVVM target printing, `offload`/`assembly`, byte payloads, and ISA properties such as `LLVMIRToISATimeInMs` and `O`.
