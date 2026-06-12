# Research: sources/meson/mesonbuild/backend/vs2013backend.py

## Purpose

`vs2013backend.py` provides the Visual Studio 2013 backend by specializing `Vs2010Backend` with VS2013 solution metadata and the default `v120` platform toolset.

## Important APIs and Data Structures

- Class: `Vs2013Backend(Vs2010Backend)`.
- Backend identity: `name = 'vs2013'`.
- Constructor fields: `vs_version = '2013'`, `sln_file_version = '12.00'`, and `sln_version_comment = '2013'`.
- Toolset method: `detect_toolset()` handles all-host-compiler `intel-cl` version 19 as `Intel C++ Compiler 19.0`; otherwise it emits `v120`.

## Control Flow

The constructor initializes base VS backend state and then changes the release-specific version strings. The inherited generation path invokes `detect_toolset()`, which reads host compilers from the environment. Intel CL receives special handling only when every host compiler has `id == 'intel-cl'`; version 19 is supported, while older versions raise. Normal compiler configurations fall back to `v120`.

## Dependencies

This module depends on `Vs2010Backend` for all actual `.sln` and `.vcxproj` generation, `MesonException` for unsupported Intel CL reporting, and Meson's compiler metadata in `environment.coredata.compilers.host`.

## Integration Points

`vs2010backend.autodetect_vs_version()` selects this class for `VisualStudioVersion == '12.0'` or Visual Studio 12 installation paths. Its metadata is consumed by inherited solution writing and its `platform_toolset` appears in project configuration XML through `create_basic_project()`.

## Risks

The same host-equals-build assumption applies here. Intel CL handling is narrow and raises only for all-Intel configurations, so mixed compiler scenarios silently use the MSVC toolset. Because the subclass has no additional XML overrides, all Visual Studio 2013 compatibility rests on the base backend plus `v120`.

## Test and Build Signals

Expected signals are Visual Studio 2013 solution comments, `12.00` solution format, and generated `.vcxproj` files with `v120` for ordinary compilers. Intel CL 19 should select `Intel C++ Compiler 19.0`; older Intel CL should fail before project generation completes.
