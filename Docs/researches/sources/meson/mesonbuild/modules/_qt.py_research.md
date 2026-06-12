# Research: sources/meson/mesonbuild/modules/_qt.py

## Purpose

`_qt.py` implements shared Qt module logic for Qt tool detection and build target generation. It provides methods for Qt resources, UI headers, MOC output, translations, and QML module support, parameterized by Qt major version.

## Important APIs and Data Structures

- `QtBaseModule` extends `ExtensionModule` and registers `has_tools`, `preprocess`, `compile_translations`, `compile_resources`, `compile_ui`, `compile_moc`, and `qml_module`.
- TypedDict keyword shapes define the accepted arguments for each public and helper method.
- `self.tools` maps Qt tool names (`moc`, `uic`, `rcc`, `lrelease`, `qmlcachegen`, `qmltyperegistrar`) to `Program` objects or `NonExistingExternalProgram`.
- Capability flags track depfile support, MOC JSON support, and QML module support based on detected Qt version.
- `_MODULE_NAME_RE` validates QML module/import identifiers.

## Control Flow

Tool discovery starts in `_detect_tools()`, which finds the Qt dependency, then `compilers_detect()` probes bindir/libexecdir, version-suffixed names, and plain names while checking tool versions. `has_tools()` reports or requires selected tools.

Resource compilation parses `.qrc` files with `_qrc_nodes()` and `_parse_qrc_deps()`, then `_compile_resources_impl()` emits one or many `CustomTarget`s using `rcc`. UI compilation creates a `build.Generator` around `uic`. MOC compilation validates headers/sources, gathers include and dependency compile arguments, optionally enables depfiles and JSON, then returns generated lists for headers and sources.

`preprocess()` is a compatibility aggregator that combines original sources with generated resources, UI files, and MOC outputs. `compile_translations()` converts `.ts` files to `.qm` with `lrelease`; when `qresource` is used it copies the qrc into the build tree, derives `.ts` names from `.qm` entries, and runs resource preprocessing.

`qml_module()` validates module name/version, creates qrc and qmldir files, optionally generates QML cache sources, installs QML/qmldir files, runs MOC JSON collection for headers, runs `qmltyperegistrar`, and finally compiles generated qrc resources.

## Dependencies

The module depends on Meson build targets/generators, dependency detection (`find_external_dependency`, Qt pkg-config/qmake dependency shape), `mlog`, XML parsing, regex validation, filesystem copying, and feature/version helpers. It also uses interpreter install/build-def APIs directly for generated qrc/qmldir and copied translation resources.

## Integration Points

Qt version-specific modules can subclass or instantiate `QtBaseModule`. Generated `CustomTarget` and `GeneratedList` objects feed directly into Meson targets as sources. Dependency inputs supply include directories, compile definitions, and generated build dependencies for MOC. The module participates in install data for translations, qmltypes, QML files, and qmldir files.

## Risks

Qt behavior varies significantly by version; depfile, JSON, qmlcachegen, and qmltyperegistrar support are guarded but still sensitive to tool output formats. `_qrc_nodes()` assumes a simple qrc XML shape and only inspects `root[0]`. Build-time generated qrc files are rejected because dependencies must be scanned at configure time. `compile_translations()` mutates `ts_files` and uses `rstrip('.qm')`, which strips any trailing characters in that set rather than a strict suffix. QML generation writes files into the build directory during configure and must avoid stale content or missing parent directories.

## Test and Build Signals

Signals include Qt module tests for missing tools, version-mismatched tools, qrc dependency scanning, depfile argument selection, generated source names, `preserve_paths`, MOC JSON output, qresource translations, and QML module outputs. Build tests should compile consumers of generated MOC/UI/RCC/QML cache sources and verify install layouts for QML modules and translation files.
