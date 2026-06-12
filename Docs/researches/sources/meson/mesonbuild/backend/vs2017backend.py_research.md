# Research: sources/meson/mesonbuild/backend/vs2017backend.py

## Purpose

`vs2017backend.py` specializes the shared Visual Studio backend for Visual Studio 2017. It updates solution metadata, selects the `v141`, LLVM, or Intel toolset, captures the Windows SDK version from the environment, and emits VS2017-compatible debug and language-standard XML.

## Important APIs and Data Structures

- Class: `Vs2017Backend(Vs2010Backend)`.
- Backend identity: `name = 'vs2017'`.
- Constructor fields: `vs_version = '2017'`, `sln_file_version = '12.00'`, and `sln_version_comment = '15'`.
- `detect_toolset()` maps all `clang-cl` compilers to `llvm`, all Intel CL 19 compilers to `Intel C++ Compiler 19.0`, and ordinary builds to `v141`; it also stores `WindowsSDKVersion` without a trailing backslash.
- `generate_debug_information()` writes `DebugFull`.
- `generate_lang_standard_info()` maps `/std:c++...` to `LanguageStandard` and `/std:c...` to `LanguageStandard_C`.

## Control Flow

Inherited generation calls `detect_toolset()` first. That method inspects host compiler IDs, applies clang-cl or Intel CL special cases, falls back to `v141`, and then records the SDK version. During native project generation, the base class calls `generate_debug_information()` when Meson debug info is enabled and `generate_lang_standard_info()` after computing file compile arguments. This subclass converts Meson/MSVC `/std:` arguments into explicit MSBuild language standard elements for IntelliSense and build settings.

## Dependencies

The file depends on `Vs2010Backend`, `MesonException`, `os.environ`, `xml.etree.ElementTree`, and host compiler metadata from Meson core data. Build typing is guarded by `TYPE_CHECKING`.

## Integration Points

`autodetect_vs_version()` selects this class for `VisualStudioVersion == '15.0'`, Visual Studio 17-style install paths, or Visual Studio 2017 install paths. It integrates with `create_basic_project()` through `platform_toolset` and `windows_target_platform_version`, and with `add_non_makefile_vcxproj_elements()` through debug-info and language-standard hooks.

## Risks

The clang-cl toolset spelling is `llvm` for VS2017, while later releases use `ClangCL`; changing this can break Visual Studio project loading. The class assumes all host compilers share the same compiler family before selecting clang-cl or Intel CL. It raises for older Intel CL versions but otherwise depends on inherited base behavior for target graph, quoting, generated files, and MSBuild compatibility.

## Test and Build Signals

Expected signals include `<PlatformToolset>v141</PlatformToolset>` for MSVC, `<PlatformToolset>llvm</PlatformToolset>` for clang-cl, correct Windows SDK version insertion when `WindowsSDKVersion` is set, `GenerateDebugInformation` set to `DebugFull`, and `LanguageStandard`/`LanguageStandard_C` entries when `/std:c++...` or `/std:c...` options are present.
