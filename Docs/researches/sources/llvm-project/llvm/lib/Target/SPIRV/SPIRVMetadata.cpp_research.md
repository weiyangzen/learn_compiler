# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMetadata.cpp

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMetadata.cpp`
- Purpose: parses OpenCL kernel argument metadata relevant to SPIR-V lowering.
- Important symbols: internal helper `getOCLKernelArgAttribute`, exported `getOCLKernelArgAccessQual` and `getOCLKernelArgTypeQual`.
- Dependencies/integration: reads either function-attached metadata or falls back to module named metadata `opencl.kernels`; assumes `CallingConv::SPIR_KERNEL`.
- Behavior notes: fallback path scans a flattened `!opencl.kernels` entry, detects the target kernel function by name, then matches attribute nodes by leading string operand.
- Risks/study notes: only operand access/type qualifiers are exposed here; function-name matching in named metadata is simple and assumes a particular metadata shape.
