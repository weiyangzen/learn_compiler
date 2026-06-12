# Research: sources/llvm-project/offload/tools/offload-tblgen/CMakeLists.txt

## Purpose
CMake rule for building the `offload-tblgen` TableGen backend.

## Important APIs/data structures
Includes LLVM `TableGen`, sets `LLVM_LINK_COMPONENTS Support`, calls `add_tablegen(offload-tblgen OFFLOAD ...)`, and optionally depends on `cxx-headers`.

## Control flow
Registers all generator source files and headers as one TableGen executable and caches `OFFLOAD_TABLEGEN_EXE`/`OFFLOAD_TABLEGEN_TARGET` for later generated-file rules.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
Forgetting a generator source here causes link failures for actions declared in the dispatcher. Header availability matters when the build prefers libc++.

## Test/build signals
The offload TableGen target must build before generated liboffload API artifacts and `%offload-tblgen` lit tests can run.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/CMakeLists.txt` (32 source lines) from work item `group_006395`.
