# Research: sources/pkg-config/glib/glib/gutils.h

Source group: `group-007626-c5d6a96fc4d1`
Grouped report: `Docs/researches/groups/group-007626-c5d6a96fc4d1_research.md`

## `sources/pkg-config/glib/glib/gutils.h`
- Purpose: public utility header exposing directory, naming, formatting, debug, executable lookup, deprecated shutdown, and bit-manipulation APIs, plus inline definitions for small bit helpers.
- Important symbols/configuration: `G_VA_COPY` portability macro; inline/export configuration via `G_INLINE_FUNC`; public enums `GUserDirectory` and `GFormatSizeFlags`; inline implementations of `g_bit_nth_lsf`, `g_bit_nth_msf`, `g_bit_storage`; Win32 macro remapping of `g_get_system_data_dirs` to a module-aware inline helper.
- Dependencies: inclusion is restricted to `<glib.h>` or GLib compilation; depends on `gtypes.h`, GLib availability/deprecation macros, and platform/compiler feature macros from configuration headers.
- Integration role: ABI surface for `gutils.c`, while also embedding performance-sensitive bit helpers directly in headers.
- Risks: several APIs/macros are deprecated or platform-specialized (`g_atexit`, Win32 DLL main macro, `g_format_size_for_display`); inline behavior changes with compiler feature macros, so generated code shape can vary by toolchain.
- Study notes: header comments are important here because many semantics are policy-level, not implementation-level. The Win32 `g_get_system_data_dirs` macro indirection is easy to miss and affects call-site behavior.
