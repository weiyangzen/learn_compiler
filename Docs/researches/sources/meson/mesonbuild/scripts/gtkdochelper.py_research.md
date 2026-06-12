# Research: sources/meson/mesonbuild/scripts/gtkdochelper.py

## Purpose
Builds and optionally installs gtk-doc documentation by coordinating gtk-doc scan, object scan, database, HTML, and cross-reference tools.

## Important APIs/Data Structures
The module-level `parser` declares many gtk-doc and compiler/linker options. `gtkdoc_run_check()` executes a tool with adjusted library paths. `build_gtkdoc()` orchestrates document generation. `install_gtkdoc()` copies generated HTML to the install tree.

## Control Flow
`run()` parses `@@`-separated option lists and calls `build_gtkdoc`. The build copies content and assets into the build tree, runs `gtkdoc-scan`, optionally `gtkdoc-scangobj`, runs `gtkdoc-mkdb`, `gtkdoc-mkhtml`, then `gtkdoc-fixxref`. During install it respects `MESON_INSTALL_PREFIX`, `DESTDIR`, and custom install dirs.

## Dependencies
Depends on gtk-doc command-line tools, compiler/linker settings, Meson path helpers, and platform helpers for Windows/Cygwin library search paths.

## Integration Points
Used by Meson's `gnome.gtkdoc()` integration. It bridges Meson build options to the gtk-doc command sequence and installation layout.

## Risks
Many arguments are string-encoded and split with `@@`. Library path setup differs by platform. File copying skips absolute paths already under the build root but otherwise assumes basenames are sufficient. gtk-doc tool output parsing is delegated to return codes.

## Test/Build Signals
A successful run leaves an `html` directory, generated devhelp files, and optionally installed documentation. Tests should cover missing tools, gobject type scanning, install dir variants, Windows command wrapping, and module version renaming.
