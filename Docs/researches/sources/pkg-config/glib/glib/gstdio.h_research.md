# Research: sources/pkg-config/glib/glib/gstdio.h

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gstdio.h`
- Purpose: public declarations/macros for GLib stdio/path wrappers.
- Important symbols/configuration: `GStatBuf` abstracts ABI differences in `struct stat`, especially 32-bit MSVC builds; on Unix, unless `G_STDIO_NO_WRAP_ON_UNIX` is defined, many APIs are macro aliases to libc (`g_open` -> `open`, etc.).
- Dependencies: `glib/gprintf.h`, `<sys/stat.h>`, GLib availability macros, and `FILE`.
- Integration role: gives callers a stable GLib-facing include while still avoiding unnecessary wrapper overhead on Unix.
- Risks: macro passthrough means behavior can differ between compilation units depending on `G_STDIO_NO_WRAP_ON_UNIX`; `GStatBuf` exists specifically to avoid ABI mismatches around `stat` layout on Windows/MSVC.
- Study notes: only a subset stays as real functions even on Unix (`g_access`, `g_chdir`, `g_unlink`, `g_rmdir`, `g_close`); most other names can be direct libc macros in user code.
