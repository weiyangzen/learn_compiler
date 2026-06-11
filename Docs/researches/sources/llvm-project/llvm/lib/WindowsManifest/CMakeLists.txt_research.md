# Research: sources/llvm-project/llvm/lib/WindowsManifest/CMakeLists.txt

Source group: `group-006704-0eea8242846a`
Grouped report: `Docs/researches/groups/group-006704-0eea8242846a_research.md`

## `sources/llvm-project/llvm/lib/WindowsManifest/CMakeLists.txt`
Purpose: declares the `LLVMWindowsManifest` component library and its optional `libxml2` integration.

Important symbols/configuration:
- Includes `GetLibraryName`.
- Chooses `LibXml2::LibXml2Static` vs `LibXml2::LibXml2` based on `LLVM_USE_STATIC_LIBXML2` when `LLVM_ENABLE_LIBXML2` is on.
- Builds `LLVMWindowsManifest` from `WindowsManifestMerger.cpp`.
- Header roots include `${LLVM_MAIN_INCLUDE_DIR}/llvm/WindowsManifest` and `${Backtrace_INCLUDE_DIRS}`.
- Links LLVM `Support` plus optional `${imported_libs}`.
- Extra `llvm-config` compatibility block computes the concrete libxml2 library path and stores it in target property `LLVM_SYSTEM_LIBS`.

Dependencies:
- Optional dependency on libxml2 and the `GetLibraryName` CMake helper.
- Uses target property inspection to bridge CMake targets into `llvm-config` metadata.

Integration role:
- Build-system glue for Windows manifest support, with explicit handling for static vs shared libxml2 and downstream `llvm-config` consumers.

Risks:
- The post-build `llvm-config` block is transitional and configuration-sensitive (`LOCATION_${build_type}` vs `LOCATION`).
- Behavior changes materially when `LLVM_ENABLE_LIBXML2` is off: imported libs and system lib propagation disappear.

Study notes:
- This file is mostly about packaging/link metadata rather than manifest logic.
- The most important detail is the compatibility bridge for `llvm-config`; that is the only nontrivial logic shown here.
