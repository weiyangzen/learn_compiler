# Research: sources/pahole/config.h.cmake

## Purpose
`config.h.cmake` is the CMake template for generating `config.h`. In this listed subset, it exposes one optional compile-time feature macro for DWARF/libdw build-id support.

## Important APIs/Data Structures
- Template directive: `#cmakedefine HAVE_DWFL_MODULE_BUILD_ID`.
- The generated header will either define or omit `HAVE_DWFL_MODULE_BUILD_ID` based on CMake checks.

## Control Flow
CMake modules call `configure_file` with this template. `FindDWARF.cmake` sets `HAVE_DWFL_MODULE_BUILD_ID` using `check_library_exists`, and CMake substitutes the template into `config.h`.

## Dependencies
The template depends on CMake's configure-file syntax and on the CMake variable `HAVE_DWFL_MODULE_BUILD_ID` being set or unset by dependency discovery.

## Integration Points
Configured `config.h` is included by build targets that need conditional code around `dwfl_module_build_id` support. `FindDWARF.cmake`, `Findargp.cmake`, and `Findobstack.cmake` all call `configure_file` against this template in the listed subset.

## Risks
Only one macro is represented here; additional configuration checks would require extending the template. Multiple find modules configure the same output, so configuration order can matter if future macros are added. The template includes a GPL comment but no include guard; generated use must tolerate repeated inclusion or wrap elsewhere.

## Test/Build Signals
The main signal is generated `config.h` containing a definition when `dwfl_module_build_id` is available and a commented-out/undefined form otherwise. Compile paths guarded by `HAVE_DWFL_MODULE_BUILD_ID` validate the result.
