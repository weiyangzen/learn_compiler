# Research: sources/meson/mesonbuild/backend/vs2012backend.py

## Purpose

`vs2012backend.py` defines the Visual Studio 2012 backend as a narrow subclass of `Vs2010Backend`. It updates solution identity metadata and selects the MSBuild platform toolset appropriate for Visual Studio 2012 or supported Intel CL usage.

## Important APIs and Data Structures

- Class: `Vs2012Backend(Vs2010Backend)`.
- Backend identity: `name = 'vs2012'`.
- Constructor fields: `vs_version = '2012'`, `sln_file_version = '12.00'`, and `sln_version_comment = '2012'`.
- Toolset method: `detect_toolset()` chooses `Intel C++ Compiler 19.0` when every host compiler is `intel-cl` version `19...`, otherwise defaults `platform_toolset` to `v110`.

## Control Flow

Instantiation calls `Vs2010Backend.__init__()` and then overwrites Visual Studio version metadata. During generation, inherited `generate()` calls `detect_toolset()` before writing project files. The method inspects `self.environment.coredata.compilers.host`; if all host compilers are Intel CL, it accepts only version 19 and raises `MesonException` for older Intel compiler versions. If no specialized toolset has been selected, it writes the Visual Studio 2012 `v110` toolset.

## Dependencies

The file depends on `Vs2010Backend` for all solution/project generation behavior, `MesonException` for unsupported Intel compiler versions, Python typing, and the build type imported only under `TYPE_CHECKING`. It relies on the environment and compiler dictionaries populated by Meson's core data.

## Integration Points

`autodetect_vs_version()` in `vs2010backend.py` imports this backend when `VisualStudioVersion` is `11.0` or `VSINSTALLDIR` indicates Visual Studio 11. The subclass feeds its `platform_toolset` and solution metadata into inherited XML generation, especially `create_basic_project()` and `generate_solution()`.

## Risks

The file assumes host and build compilers are the same, as noted by the inline TODO. Mixed compiler sets are not treated as Intel CL, and unsupported Intel versions fail during generation. The class inherits all VS2010-era XML behavior, so any VS2012-specific MSBuild differences not expressed by `v110` or solution metadata would need explicit overrides.

## Test and Build Signals

Signals include generated solutions identifying as Visual Studio 2012 with format version `12.00`, projects containing `<PlatformToolset>v110</PlatformToolset>` for normal MSVC compilers, and Intel CL 19 projects using `Intel C++ Compiler 19.0`. Negative coverage should confirm older Intel CL versions raise a clear `MesonException`.
