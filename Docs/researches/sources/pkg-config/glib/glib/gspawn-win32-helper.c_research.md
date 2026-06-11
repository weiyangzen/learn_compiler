# Research: sources/pkg-config/glib/glib/gspawn-win32-helper.c

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gspawn-win32-helper.c`
- Purpose: helper executable used on Windows to perform process-launch steps that the main GLib process cannot do safely/reliably itself, such as changing directory, redirecting stdio, and closing inherited CRT file descriptors before spawning the real child.
- Build/entry-point behavior: compiled as a GUI app by default (`WinMain`) to avoid flashing a console window; can use `main` if `HELPER_CONSOLE` is defined.
- Shared contract: includes `gspawn-win32.c` with `GSPAWN_HELPER` defined to reuse constants like `ARG_*`, `CHILD_*`, and `dup_noninherited()`.
- Important routines: `write_err_and_exit()` reports structured failure back to the parent over a pipe; `protect_wargv()` applies Windows CRT quoting rules for wide-character argv reconstruction; the main body interprets helper arguments, performs `dup2`, `_wchdir`, fd closing, then `_wspawnv[p]`.
- Windows-specific quirks: optional invalid parameter handler for newer MSVC runtimes suppresses hard aborts on bad descriptors during `_get_osfhandle`; it uses `__wgetmainargs()` to obtain wide-character argv/env.
- Integration role: orchestrated by `gspawn-win32.c` when direct `_spawn*` is insufficient, then reports either an error code/errno pair or the spawned child handle back to the parent.
- Risks: hard-coded fd close scan `for (i = 3; i < 1000; i++)` is heuristic; correctness depends on exact parent/helper argument protocol and HANDLE duplication timing via the sync pipe.
- Study notes: compare this file with `do_spawn_with_pipes()` in `gspawn-win32.c`; they are two halves of the same spawn protocol.
