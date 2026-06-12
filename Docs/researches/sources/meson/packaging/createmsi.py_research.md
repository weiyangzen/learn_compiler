# Research: sources/meson/packaging/createmsi.py

## Purpose
This Windows release helper builds a 64-bit MSI installer for Meson and Ninja. It stages a PyInstaller-built Meson executable, bundles Ninja, generates WiX XML, includes the Visual C++ runtime merge module, ensures WiX tooling is present, and builds the final `.msi`.

## Important APIs/Data Structures
Constants include `WINVER_CHECK`, `NUGET_INDEX`, and `WIXEXT_TOOL`. `gen_guid()` produces component GUIDs. `Node` stores directory and file lists with simple type assertions. `PackageGenerator` holds product metadata, version, staging directories, WiX file names, output name, redistributable path, feature metadata, and component lists. Methods include `build_dist()`, `del_infodirs()`, `generate_files()`, `build_features()`, `create_xml()`, and `build_package()`. Helper functions are `is_nuget_source_active()`, `is_wixext_installed()`, and `install_wix()`.

## Control Flow
The main block verifies it is run from the Meson source root, installs WiX if absent, installs the WiX UI extension if absent, upgrades PyInstaller, constructs `PackageGenerator`, builds staging directories, generates WiX XML, and invokes WiX build. `build_dist()` clears staging dirs, runs PyInstaller with Meson's hook directory, moves the generated Meson bundle, removes incompatible metadata dirs, verifies `meson.exe`, creates a Ninja staging dir, and copies `ninja.exe`. `generate_files()` builds the WiX package tree, standard install directory, VCRedist merge, UI, features, component refs, and pretty-prints XML before patching in a CDATA-like Windows version condition. `create_xml()` recursively converts staged files/directories into WiX `Directory`, `Component`, and `File` elements.

## Dependencies
Dependencies include `subprocess`, `shutil`, `uuid`, `sys`, `os`, `glob`, `xml.etree.ElementTree`, `xml.dom.minidom`, and Meson's `coredata.version`. External dependencies are Windows, PyInstaller, Ninja, WiX CLI, dotnet tool/nuget, WiX UI extension, and installed Visual Studio redistributable merge modules at hard-coded glob paths.

## Integration Points
The script consumes the source tree's `meson.py`, `packaging/hook-mesonbuild.py`, `packaging/License.rtf`, and Meson version. It outputs `meson-<version>-64.msi`, `meson.wxs`, and staging directories. The generated installer adds Meson to system PATH and includes Ninja as an optional feature.

## Risks
The script is highly environment-specific. Hard-coded Visual Studio redistributable globs can break with new VS layouts. It installs or upgrades global tools (`wix`, PyInstaller) as part of execution. WiX IDs are derived from paths and sanitized only for a few characters. Component GUIDs are generated each run, which is normal for packaging generation but affects reproducibility. It assumes x64 packaging and Windows 10+ version gating.

## Test/Build Signals
Signals include successful PyInstaller output containing `meson.exe`, Ninja staging containing `ninja.exe`, valid generated `meson.wxs`, successful `wix build`, and smoke tests installing the MSI and running `meson --version`, `meson setup`, and Ninja builds on Windows.
