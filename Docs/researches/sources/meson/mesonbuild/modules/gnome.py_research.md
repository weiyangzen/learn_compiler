# Research: sources/meson/mesonbuild/modules/gnome.py

## Purpose
This module implements Meson's `gnome` extension module. It centralizes GLib/GNOME build helpers for resources, GObject Introspection, schemas, Yelp help, gtk-doc, D-Bus code generation, enum and marshal generation, and Vala API generation. Its methods mostly translate Meson DSL calls into `CustomTarget` subclasses, install scripts, generated dependencies, and development-environment variables.

## Important APIs/Data Structures
`GnomeModule` exposes `post_install`, `compile_resources`, `generate_gir`, `compile_schemas`, `yelp`, `gtkdoc`, `gtkdoc_html_dir`, `gdbus_codegen`, `mkenums`, `mkenums_simple`, `genmarshal`, and `generate_vapi`. TypedDicts define keyword contracts for each method. Specialized target classes imported from `mesonbuild.modules` include `GResourceTarget`, `GResourceHeaderTarget`, `GirTarget`, `TypelibTarget`, and `VapiTarget`. Helper state includes cached `gir_dep`, `giscanner`, `gicompiler`, install-script de-duplication flags, a mutable development environment, and cached native GLib version.

## Control Flow
Initialization registers all public methods and later `initialize()` registers custom holder maps for GNOME-specific target classes. Tool lookup is funneled through `_find_tool()`, which maps GNOME tools to pkg-config dependencies and native/cross behavior. Resource compilation probes GLib version, validates generated dependencies, derives source directories, and emits either a `.gresource` target or paired C/header targets. GIR generation is the largest path: it ensures a host C compiler, unwraps introspection targets, collects compiler/linker/dependency flags, creates a filelist, builds a `g-ir-scanner` `GirTarget`, then builds a `g-ir-compiler` `TypelibTarget` and updates `GI_TYPELIB_PATH`. The remaining methods construct targeted command lines for GLib schemas, Yelp translation targets, gtk-doc internal scripts, gdbus-codegen outputs, glib-mkenums templates, glib-genmarshal source/header outputs, and vapigen VAPI targets plus an `InternalDependency`.

## Dependencies
The module depends heavily on Meson internals: `build`, `interpreter`, `mesonlib`, `mlog`, dependency objects, `PkgConfigDependency`, `PkgConfigInterface`, typed kwarg decorators, and option handling. External tools include GLib tools (`glib-compile-resources`, `glib-compile-schemas`, `gdbus-codegen`, `glib-genmarshal`, `glib-mkenums`), GObject Introspection tools, gtk-doc tools, gettext/itstool tools for Yelp, and `vapigen`.

## Integration Points
All public methods are Meson DSL entry points. Generated targets participate in backend target graphs through `ModuleReturnValue`. `post_install()` returns executable serialisations for install-time cache updates. `postconf_hook()` appends accumulated GNOME development variables to `build.Build.devenv`. `generate_vapi()` returns an `InternalDependency` so downstream Meson targets can consume generated VAPI files and linked libraries. GIR and typelib generation integrate with pkg-config uninstalled environments so subproject dependencies can be discovered by external scanner tools.

## Risks
Many branches are version-sensitive, especially GLib resource dependency handling, gdbus output modes, genmarshal options, and g-ir-scanner option support. Command assembly mixes source-tree and build-tree paths, so incorrect subdir or generated-file handling can break cross builds or out-of-tree builds. GIR flag filtering is intentionally lossy because scanner tools accept only subsets of compiler/linker flags. Some deprecations preserve historical behavior, making behavior changes risky for old projects. External tool availability and exact versions are major failure modes.

## Test/Build Signals
Useful signals include Meson tests that exercise GNOME module DSL calls, build graph output for generated custom targets, install script serialization, and warnings/deprecations. Practical build validation should cover old and new GLib/GObject-Introspection versions, generated resource XML files, installed and uninstalled GIR/VAPI consumption, gtk-doc `check`, gdbus docbook/rst/markdown outputs, and cross-build tool selection.
