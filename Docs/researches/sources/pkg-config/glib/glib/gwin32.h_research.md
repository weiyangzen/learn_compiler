# Research: sources/pkg-config/glib/glib/gwin32.h

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gwin32.h`
Purpose: declares the Win32-specific GLib API surface and platform-gated compatibility macros.

- Important symbols: `g_win32_ftruncate()`, locale/error/path/version/filename helpers, deprecated installation-directory APIs, UTF-8 suffixed replacements, `G_WIN32_IS_NT_BASED()`, `G_WIN32_HAVE_WIDECHAR_API()`.
- Header policy: only valid via `<glib.h>` or GLib compilation; most declarations are further gated by `G_PLATFORM_WIN32` or `G_OS_WIN32`.
- Integration role: exposes Windows-only helpers while keeping them invisible on non-Windows targets.
- ABI detail: on `_WIN64`, macro aliases redirect the legacy non-suffixed installation-directory functions to the UTF-8 variants.
- Risks: platform macro layering is easy to misuse; some declarations exist only under `G_OS_WIN32`, while others are under `G_PLATFORM_WIN32`.
- Study notes: the long comment documents which MSVC/mingw headers provide POSIX-like functions, underscoring that GLib prefers UTF-8 wrappers instead of direct CRT calls.
