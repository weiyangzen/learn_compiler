# Research: sources/llvm-project/llvm/lib/Target/PowerPC/TargetInfo/CMakeLists.txt

Source group: `group-006558-33c65b9a3548`
Grouped report: `Docs/researches/groups/group-006558-33c65b9a3548_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/TargetInfo/CMakeLists.txt`
CMake fragment defining the `LLVMPowerPCInfo` component library.

Important symbols/configuration:
- `add_llvm_component_library(LLVMPowerPCInfo ...)`
- Source list contains only `PowerPCTargetInfo.cpp`.
- Links against `MC` and `Support`.
- Added to LLVM component `PowerPC`.

Dependencies:
- Build-time dependency on LLVM MC and Support components only.

Integration role:
- Builds the target-info layer for PowerPC target registration, separate from codegen/MC backend libraries.
- This is the library that exposes PowerPC target descriptors to the rest of LLVM.

Risks:
- Minimal file; the main maintenance risk is component wiring drift if source files or link dependencies change.

Study notes:
- This file shows the target-info layer is intentionally small and isolated from the larger PPC backend.
