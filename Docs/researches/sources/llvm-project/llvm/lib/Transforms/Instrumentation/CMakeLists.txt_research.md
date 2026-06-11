# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/CMakeLists.txt

Source group: `group-006664-98b0fdf49222`
Grouped report: `Docs/researches/groups/group-006664-98b0fdf49222_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/CMakeLists.txt`
Purpose: declares the `LLVMInstrumentation` component library and enumerates the instrumentation pass implementation units built into it.

Important symbols/configuration:
- `add_llvm_component_library(LLVMInstrumentation ...)` includes the files in this work item plus many sibling passes such as `DataFlowSanitizer.cpp`, `InstrProfiling.cpp`, `SanitizerCoverage.cpp`, `ThreadSanitizer.cpp`, `HWAddressSanitizer.cpp`, and others.
- `DEPENDS intrinsics_gen` shows these sources rely on generated intrinsic declarations.
- `LINK_COMPONENTS` lists required LLVM subsystems: `Analysis`, `Core`, `Demangle`, `MC`, `Support`, `TargetParser`, `TransformUtils`, `ProfileData`.

Dependencies/integration role:
- This file is the build-system integration point that groups instrumentation passes into one LLVM component library and exposes headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/Transforms`.

Risks:
- Adding/removing a pass source here directly changes library composition; mismatches with headers, generated intrinsics, or link components would surface as build/link failures.
- The library’s broad dependency surface reflects how instrumentation passes commonly span IR, analysis, target parsing, and profiling infrastructure.

Study notes:
- Manifest order here is useful for locating related passes in the same subsystem; it also shows `BlockCoverageInference.cpp` is shipped as part of the general instrumentation library rather than a standalone profiling-only target.
