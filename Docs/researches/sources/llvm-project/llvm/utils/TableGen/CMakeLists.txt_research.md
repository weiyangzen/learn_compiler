# Research: sources/llvm-project/llvm/utils/TableGen/CMakeLists.txt

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/CMakeLists.txt`
- Purpose: Top-level CMake wiring for TableGen utilities, splitting bootstrapping support into `Basic` and reusable backend support into `Common`, then defining `llvm-min-tblgen` and `llvm-tblgen`.
- Important configuration: `add_subdirectory(Basic)` and `add_subdirectory(Common)` establish the two-stage build. `llvm-min-tblgen` is intentionally limited and built from `llvm-min-tblgen.cpp` plus `obj.LLVMTableGenBasic`; `llvm-tblgen` adds the full emitter list plus `obj.LLVMTableGenCommon`.
- Dependency model: Comments document the bootstrap constraint: `llvm-min-tblgen` must not depend on `TableGenCommon` because `TableGenCommon` itself depends on outputs from the minimal generator, including value types. `intrinsics_gen` is an explicit dependency for `llvm-tblgen`.
- Integration role: This file defines which emitters are present in the full tool, including `CTagsEmitter.cpp`, `CallingConvEmitter.cpp`, `CodeEmitterGen.cpp`, and `CodeGenMapTable.cpp`. It is the build-level index for backend availability.
- Risks: The object-library split is subtle; moving shared sources out of `LLVMTableGenBasic` into the wrong target can cause duplicate compilation or bootstrap cycles. The note about at least one direct source being required reflects CMake linker/toolchain inference sensitivity.
- Study notes: This file is the quickest way to see which generators are available in minimal vs full TableGen and which components are considered bootstrap-safe.
