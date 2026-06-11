# Research: sources/llvm-project/llvm/utils/TableGen/Common/CMakeLists.txt

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CMakeLists.txt`
- Purpose: Builds `LLVMTableGenCommon`, the reusable object/static library containing most shared TableGen backend support.
- Important configuration: Links `Support` and `TableGen`, includes source files for GlobalISel support plus core helpers like `AsmWriterInst.cpp`, `CodeGenInstruction.cpp`, `CodeGenTarget.cpp`, `InstructionEncoding.cpp`, and `VarLenCodeEmitterGen.cpp`.
- Dependency model: `LINK_LIBS LLVMTableGenBasic` shows the layering: `Common` sits above `Basic`. `DEPENDS vt_gen intrinsics_gen` confirms generated value-type and intrinsic data are prerequisites for this library.
- Integration role: The full `llvm-tblgen` target consumes `obj.LLVMTableGenCommon`; this CMake file defines the compilation unit boundary for backend-shared logic versus bootstrap-safe basics.
- Risks: Because this is an object library used by `llvm-tblgen`, source placement matters for duplicate compilation and bootstrap cycles. The explicit public include directory allows headers as `"Common/*.h"`, so path stability matters to downstream includes.
- Study notes: The comment explains the central build distinction from `Basic`: `Common` is allowed to depend on `vt_gen`, which matches code like `Types.cpp` and other components needing generated value-type artifacts.
