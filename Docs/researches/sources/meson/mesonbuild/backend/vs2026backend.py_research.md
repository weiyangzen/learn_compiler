# Research: sources/meson/mesonbuild/backend/vs2026backend.py

## Purpose

`vs2026backend.py` introduces the Visual Studio 2026 backend specialization. It mirrors the newer Visual Studio subclass pattern with VS2026 solution metadata, default `v145` platform toolset, clang-cl/Intel CL handling, genvslite support, Windows SDK version propagation, and language/debug XML hooks.

## Important APIs and Data Structures

- Class: `Vs2026Backend(Vs2010Backend)`.
- Backend identity: `name = 'vs2026'`.
- Constructor: `__init__(build, gen_lite=False)` forwards to `Vs2010Backend` and sets `sln_file_version = '12.00'`, `sln_version_comment = 'Version 18'`.
- `detect_toolset()` selects `ClangCL` for clang-cl, `Intel C++ Compiler 19.0` for Intel CL 19, otherwise `v145`; it sets `vs_version = '2026'` and reads `WindowsSDKVersion`.
- `generate_debug_information()` writes `DebugFull`.
- `generate_lang_standard_info()` maps `/std:c++...` and `/std:c...` into `LanguageStandard` and `LanguageStandard_C`.

## Control Flow

The subclass enters through inherited Visual Studio generation. Toolset detection occurs before any projects are emitted, setting release-specific MSBuild values. Native project generation invokes the subclass debug and language-standard hooks while the base class handles all source, dependency, linker, generator, utility, and solution emission. When constructed with `gen_lite=True`, the base class generates makefile-style project elements while this class supplies the release identity and toolset.

## Dependencies

Dependencies are the base `Vs2010Backend`, `os.environ`, `xml.etree.ElementTree`, and Meson's compiler metadata. The `Build` import is type-checking only.

## Integration Points

`autodetect_vs_version()` selects this class for Visual Studio version `18.0`, Visual Studio 26 strings, or Visual Studio 2026 install paths. Its `v145` default toolset and `Version 18` solution comment flow into inherited Visual Studio artifact generation.

## Risks

This is a forward-looking backend, so the `v145`, `Version 18`, `VisualStudioVersion == '18.0'`, and language-standard enum assumptions need validation against the actual Visual Studio 2026 MSBuild toolset. Intel CL non-19 versions fall back instead of raising. Like other newer subclasses, `vs_version` is set during detection rather than construction.

## Test and Build Signals

Signals include generated solutions identifying as `Version 18`, projects using `v145` by default and `ClangCL` under clang-cl, SDK version propagation from `WindowsSDKVersion`, successful genvslite generation, and Visual Studio/MSBuild accepting `DebugFull`, `LanguageStandard`, and `LanguageStandard_C` values.
