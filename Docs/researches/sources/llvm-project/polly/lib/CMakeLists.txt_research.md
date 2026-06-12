# Research: sources/llvm-project/polly/lib/CMakeLists.txt

## Purpose

This CMake file defines how Polly's `lib` sources are assembled into the main `Polly` pass plugin/object target and optional loadable `LLVMPolly` module. It is the build integration point for the analysis, transform, code generation, support, pass, exchange, plugin, and bundled ISL components under `polly/lib`.

The file also groups ISL codegen sources, links Polly against its external ISL target, configures IDE source grouping, and adds generated-intrinsics dependencies when Polly is built inside LLVM.

## Important APIs and Data Structures

- `ISL_CODEGEN_FILES` groups the ISL AST and codegen translation units: `CodeGen/IslAst.cpp`, `CodeGen/IslExprBuilder.cpp`, `CodeGen/IslNodeBuilder.cpp`, and `CodeGen/CodeGeneration.cpp`.
- `POLLY_HEADER_FILES` is populated only for MSVC/Xcode IDE organization via `file(GLOB_RECURSE ...)`.
- `POLLY_COMPONENTS` lists LLVM component libraries required by Polly, including support, core IR, scalar opts, transform utils, analysis, IPO, passes/plugins, linker, IRReader, bitcode/object/parser/profile/target components, and vectorization.
- `add_llvm_pass_plugin(Polly NO_MODULE SUBPROJECT Polly ...)` creates the main Polly target and object library machinery used by LLVM's pass plugin infrastructure.
- `target_link_libraries(Polly PUBLIC ${ISL_TARGET})` links the main Polly target to the configured ISL target.
- `add_polly_loadable_module(LLVMPolly Plugin/Polly.cpp $<TARGET_OBJECTS:obj.Polly>)` creates a loadable module when the platform and PIC settings support it.

## Control Flow

Configuration starts by disabling RTTI with `LLVM_NO_RTTI`, then declares the ISL codegen file group and descends into `External` to build or configure ISL.

It optionally gathers headers for IDEs, declares LLVM component dependencies, and then creates the `Polly` pass plugin target with a long explicit source list. The source list includes the files from this work item: `Analysis/ScopInfo.cpp`, `CodeGen/BlockGenerators.cpp`, the `${ISL_CODEGEN_FILES}` group containing `CodeGeneration.cpp`, `IslAst.cpp`, and `IslExprBuilder.cpp`, plus `CodeGen/IRBuilder.cpp`.

After target creation, IDE source groups are configured if needed. The main `Polly` target is linked against ISL. The file then either creates a dummy `LLVMPolly` target on unsupported configurations or builds a real loadable module from `Plugin/Polly.cpp` and `$<TARGET_OBJECTS:obj.Polly>`.

Finally, if the `intrinsics_gen` target exists, `obj.Polly` depends on it so generated LLVM intrinsic headers are available before compiling Polly sources.

## Dependencies

The file depends on LLVM's CMake helper functions and variables, including `add_llvm_pass_plugin`, `LINK_COMPONENTS`, `LLVM_ENABLE_PIC`, `TARGET_OBJECTS`, `intrinsics_gen`, and platform variables such as `WIN32`, `CYGWIN`, `MSVC_IDE`, and `XCODE`.

It depends on Polly-specific CMake helpers and variables such as `add_polly_loadable_module`, `setup_polly_source_groups`, `POLLY_SOURCE_DIR`, and `ISL_TARGET`.

The source list encodes dependencies across Polly's libraries by compiling all major implementation files into one target instead of separate per-directory libraries.

## Integration Points

This is the build bridge between Polly source files and LLVM tools. With `LLVM_POLLY_LINK_INTO_TOOLS=ON`, the `Polly` target can be linked into LLVM tools and Polly unit tests. The optional `LLVMPolly` module supports `-load` style plugin use where loadable modules are supported.

The `ISL_CODEGEN_FILES` grouping is an integration point for the ISL AST/codegen pipeline. Adding a new required file to that pipeline usually needs an update here unless it is included through another target.

The comments around `LLVMPolly` intentionally avoid linking LLVM component libraries into the loadable module because they are expected to already exist in the host process; only ISL is linked to avoid duplicate command-line option registration.

## Risks

The source list is explicit. Adding new `.cpp` files under Polly without updating this file can produce unresolved symbols or missing functionality.

Duplicate or overly broad LLVM component dependencies can make Polly harder to link in some configurations, while missing components can fail late at link time.

The loadable module path is platform-sensitive. `WIN32`, `CYGWIN`, or non-PIC builds intentionally get a dummy target, so tests or packaging that assume a real `LLVMPolly` shared object must account for this.

The comment notes that Polly unconditionally uses no RTTI and no exceptions, and `DISABLE_PCH_REUSE` is used because this can conflict with LLVM PCH settings. Changing those options may affect ABI and build compatibility.

## Test and Build Signals

The primary signal is successful CMake configuration and build of `Polly`, `obj.Polly`, and, where supported, `LLVMPolly`.

Build failures from this file usually appear as unknown CMake commands/variables, missing source paths, missing LLVM components, unresolved symbols, or ISL link failures.

A practical smoke signal is whether the files in this work item compile into `obj.Polly` and whether tools can load or link Polly without duplicate command-line option registration.
