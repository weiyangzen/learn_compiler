# Research: sources/pkg-config/glib/glib/Makefile.am

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/glib/glib/Makefile.am`
Purpose: automake file for building `libglib-2.0.la` inside the vendored GLib; important symbols are generated `glibconfig-stamp`, optional `gnulib` printf fallback, large `libglib_2_0_la_SOURCES` list, platform-specific source additions, public/deprecated header lists, `glib-public-headers.txt`, Win32 resource/MSVC import-lib rules, and link flags using hidden visibility. Dependencies: `glib.mk`, outputs from `configure.ac`, libcharset/gnulib subdirs, thread/platform conditionals, and many C sources; integration role is the concrete build manifest for the bundled GLib library. Risks/study notes: source list and header exports are ABI-significant, and platform branches mean build behavior differs materially across OS/toolchains.
