# Research: sources/meson/mesonbuild/envconfig.py

## Purpose

`envconfig.py` defines Meson's machine-file and environment-configuration data structures plus platform detection helpers. It models machine properties, binaries, CMake variables, CPU/system identity, and whether binaries for a machine can run on the current build machine.

## Important APIs/Data Structures

- `known_cpu_families`, `CPU_FAMILIES_64_BIT`, `ENV_VAR_COMPILER_MAP`, `ENV_VAR_TOOL_MAP`, and `ENV_VAR_PROG_MAP` define recognized platform and environment-variable names.
- `CMakeSkipCompilerTest` enumerates CMake compiler-test policies.
- `Properties` wraps machine-file properties such as sysroot, pkg-config libdir, CMake behavior, Java home, and bindgen clang arguments.
- `MachineInfo` stores `system`, `cpu_family`, `cpu`, `endian`, `kernel`, and `subsystem` and exposes platform predicate methods.
- `BinaryTable` stores configured tool commands and handles deprecated `pkgconfig` naming plus compiler cache parsing.
- `CMakeVariables` validates machine-file CMake variable values.
- Detection helpers include `detect_windows_arch()`, `detect_cpu_family()`, `detect_cpu()`, `detect_kernel()`, `detect_subsystem()`, `detect_system()`, `detect_machine_info()`, and `machine_info_can_run()`.

## Control Flow

`Properties` returns typed values from raw machine-file data, applying defaults for CMake behavior and validating fields such as absolute `cmake_toolchain_file`, enum-valued `cmake_skip_compiler_test`, and string-list `bindgen_clang_arguments`.

`MachineInfo.from_literal()` validates required machine fields, warns on unknown CPU families or endian values, and builds a normalized `MachineInfo`. Instance methods answer platform questions and provide executable/object suffixes and path class selection.

`BinaryTable` normalizes string or list command entries, handles deprecated `pkgconfig` versus `pkg-config`, detects `sccache` or `ccache`, strips cache wrappers from compiler entries through `parse_entry()`, and returns configured commands through `lookup_entry()`.

Detection functions use Python's `platform`, `sys.platform`, Meson platform helpers, environment variables, and compiler built-in defines to canonicalize CPU family and CPU names. Windows architecture detection accounts for WOW64 and Visual Studio target architecture. Kernel/subsystem helpers map Meson systems to lower-level kernels and Apple subsystem names. `machine_info_can_run()` compares current detected system/subsystem and permits common native 32-bit-on-64-bit cases.

## Dependencies

The module depends on Python platform/sys/os modules, Meson's `mesonlib`, logging, `ExternalProgram`, path classes, compiler dictionaries, and compiler built-in define APIs. It is an input-side complement to later configuration state stored in coredata.

## Integration Points

Machine and binary data from native/cross files flow through these classes into environment setup, compiler detection, dependency detection, and build/run decisions. Dependency modules use `MachineInfo` predicates and `Properties` accessors for sysroots, pkg-config libdirs, Java home, and CMake behavior.

## Risks

CPU and OS detection is necessarily heuristic. Python's platform values, compiler target defines, WOW64, chroots, cross files, MSYS2, and mixed 32/64-bit userlands can disagree. Unknown CPU families only warn, so downstream code may still see unexpected values. `MachineInfo` fields are typed as strings but `detect_machine_info(None)` can produce `None` CPU fields at runtime. Deprecated `pkgconfig` handling must preserve compatibility while avoiding conflicting definitions.

## Test/Build Signals

Signals include machine-file validation errors, sysroot/pkg-config/CMake property behavior, CPU family canonicalization on Windows, ARM, AArch64, PPC, MIPS, and BSD/AIX systems, compiler-cache parsing, deprecated `pkgconfig` warnings, SunOS kernel detection, MSYS2 architecture environment handling, and `machine_info_can_run()` decisions for same-system and 32-bit-on-64-bit cases.
