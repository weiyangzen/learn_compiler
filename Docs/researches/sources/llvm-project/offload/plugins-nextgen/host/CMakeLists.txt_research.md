# Research: sources/llvm-project/offload/plugins-nextgen/host/CMakeLists.txt

## Purpose
This CMake file builds the next-generation host offload plugin library and declares the host triples that libomptarget should consider for testing and target registration. It is the build entry for `omptarget.rtl.host`.

## Important APIs/Data Structures
The key CMake commands are `add_target_library`, `target_sources`, `target_include_directories`, `list(APPEND ...)`, and `set(... PARENT_SCOPE)`. The local `machine` variable is derived from `CMAKE_SYSTEM_PROCESSOR`, with `ppc64le` normalized to `ppc64` for the target-library name.

## Control Flow
The script first derives `machine`, creates `omptarget.rtl.host`, adds `src/rtl.cpp`, and exposes `${LIBOMPTARGET_INCLUDE_DIR}` privately. It then matches `CMAKE_SYSTEM_PROCESSOR` against supported 64-bit host architectures. For each known architecture, it appends the corresponding target triple to `LIBOMPTARGET_SYSTEM_TARGETS` and propagates the updated value to the parent scope.

## Dependencies
The file depends on the parent offload CMake infrastructure providing `add_target_library`, `LIBOMPTARGET_INCLUDE_DIR`, and `LIBOMPTARGET_SYSTEM_TARGETS`. It assumes CMake processor strings such as `ppc64le`, `ppc64`, `x86_64`, `aarch64`, `s390x`, `riscv64`, and `loongarch64`.

## Integration Points
The generated `omptarget.rtl.host` library is the plugin implemented by `host/src/rtl.cpp`. The parent-scope target triples inform broader libomptarget configuration and test target selection.

## Risks
Unsupported or differently spelled processor names silently skip target-triple registration even though the library is still created. The `ppc64le` normalization means the library machine name and reported triple are intentionally different; changes should preserve that split. Adding a new host architecture requires updating both this file and the runtime architecture selection in `host/src/rtl.cpp`.

## Test/Build Signals
Configure output should include creation of `omptarget.rtl.host`, and the target should compile `src/rtl.cpp` with libomptarget headers available. On supported processors, `LIBOMPTARGET_SYSTEM_TARGETS` should contain exactly the expected host triple for that platform.
