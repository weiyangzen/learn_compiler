# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/CMakeLists.txt

Source group: `group-006653-6bc5b93c7dfb`
Grouped report: `Docs/researches/groups/group-006653-6bc5b93c7dfb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/CMakeLists.txt`

Purpose: defines the `LLVMInstCombine` component library build for the InstCombine transform implementation.

Important configuration:
- `add_llvm_component_library(LLVMInstCombine ...)` builds the library from the listed source files such as `InstructionCombining.cpp`, `InstCombineCalls.cpp`, `InstCombineCompares.cpp`, and other opcode/domain-specific combine units.
- `ADDITIONAL_HEADER_DIRS` exposes include roots under `llvm/Transforms` and `llvm/Transforms/InstCombine`.
- `DEPENDS intrinsics_gen` means generated intrinsic headers/tables must exist before building.
- `LINK_COMPONENTS` declares direct LLVM component dependencies: `Analysis`, `Core`, `Support`, `TransformUtils`.

Dependencies/integration:
- This is build-system glue for the InstCombine pass library, not pass logic itself.
- The source list shows InstCombine is split by operation families plus a central driver file.
- `intrinsics_gen` implies InstCombine sources consume generated intrinsic declarations/IDs.

Risks:
- Build correctness depends on this source list staying synchronized with actual implementation files; omissions silently drop functionality from the library.
- Link component declarations are minimal and must match real usage; missing components surface as build/link failures rather than runtime issues.

Study notes:
- Useful as a map of InstCombine’s internal file decomposition.
- The file confirms InstCombine is packaged as a standalone LLVM component library, which matters for pass registration/linking in downstream builds.
