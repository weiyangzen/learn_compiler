# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMetadata.h

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMetadata.h`
- Purpose: declares metadata query helpers for SPIR-V-targeted IR.
- Important symbols: `getOCLKernelArgAccessQual`, `getOCLKernelArgTypeQual`.
- Dependencies/integration: includes LLVM metadata/module headers; consumers can call these without depending on SPIR-V backend internals.
- Study note: header scope is narrow; it exposes only the OpenCL kernel attribute queries implemented in the `.cpp`.
