# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCtorDtorLowering.cpp

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCtorDtorLowering.cpp`
- Purpose: module pass that lowers `llvm.global_ctors` / `llvm.global_dtors` into SPIR-V-friendly globals plus optional synthetic init/fini kernels for OpenMP device code.
- Important symbols/configuration:
  - CLI opts:
    - `spirv-lower-global-ctor-dtor-id` overrides the unique suffix used in generated globals.
    - `spirv-emit-init-fini-kernel` toggles kernel emission.
  - `getHash` generates a per-module ID from `Module::getSourceFileName()`.
  - `addKernelAttrs` marks generated functions as `SPIR_KERNEL` with `uniform-work-group-size=true`.
  - `createInitOrFiniKernelFunction` creates weak ODR kernels `spirv$device$init` / `spirv$device$fini`.
  - `createInitOrFiniCalls` synthesizes the loop that walks `__init_array_*` forward or `__fini_array_*` backward and calls each callback.
  - `createInitOrFiniGlobals` explodes ctor/dtor arrays into named globals in address space `1` with section names `.init_array.<priority>` / `.fini_array.<priority>`.
  - `lowerCtorsAndDtors` only runs for `omp::isOpenMPDevice(M)`.
- Dependencies: SPIR-V base info/constants, LLVM IR construction, OpenMP device detection, MD5, module-utils support, pass infrastructure.
- Integration role: adapts traditional ELF-style ctor/dtor arrays to the SPIR-V/offload runtime model, especially because `spirv-link` does not synthesize section boundary symbols.
- Risks:
  - Pass is OpenMP-device-only; other SPIR-V uses do not get this lowering.
  - Runtime cooperation is assumed for `__init_array_start/end` and `__fini_array_start/end`.
  - Global identity is only semi-unique unless overridden.
- Study notes: the big conceptual point is that SPIR-V cannot directly model section-based ctor/dtor machinery, so this pass converts it into explicit globals plus callable kernels.
