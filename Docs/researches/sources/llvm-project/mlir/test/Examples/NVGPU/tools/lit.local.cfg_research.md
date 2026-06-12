# Research: sources/llvm-project/mlir/test/Examples/NVGPU/tools/lit.local.cfg

Purpose
This lit config marks the NVGPU Python helper directory as non-test content.

Important APIs/data structures
It sets `config.unsupported = True`.

Control flow
There is no conditional behavior; all files in the directory are unsupported as tests.

Dependencies
It depends only on lit's `config` object.

Integration points
The helper modules are imported by NVGPU chapter tests but should not be run directly by lit.

Risks
If executable tests are later added under `tools`, this blanket unsupported marker would hide them.

Test/build signals
Lit discovery should not attempt to execute `nvdsl.py` or `nvgpucompiler.py` as standalone tests.
