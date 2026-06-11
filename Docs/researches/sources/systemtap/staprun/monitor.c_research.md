# Research: sources/systemtap/staprun/monitor.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/monitor.c`
Purpose: optional interactive monitor UI for live probe status plus stdin-redirection support for scripts.

Important symbols/configuration:
- When `HAVE_MONITOR_LIBS` is set:
  - curses/panel UI with status/output/help windows
  - JSON status parsing from `/proc/systemtap/<modname>/monitor_status`
  - control writes to `/proc/systemtap/<modname>/monitor_control`
  - sortable columns via comparator table `comp_fn`
  - output history ring `History_Queue`
- Always-built stdin helpers:
  - `redirect_stdin()` writes typed bytes into `/proc/systemtap/<modname>/__stdin`
  - `read_stdin_setup()` switches terminal to noncanonical/no-echo mode and spawns detached thread
  - `read_stdin_cleanup()` restores terminal flags

Dependencies:
- Optional: `json-c`, `ncurses`, `panel`, pthreads.
- Procfs monitor files exported by the kernel module.
- `cleanup_and_exit()` from `mainloop.c`.

Integration role:
- Extends `stapio` into an interactive TUI when `-M` is enabled.
- Also provides a separate path for forwarding stdin into running scripts.

Risks:
- Curses and pthread state are intertwined; resize/render/input sequencing is nontrivial.
- `disable_curses` mode still uses monitor output paths but loses interactive behavior.
- `redirect_stdin()` busy-waits for `__stdin` file creation.
- Terminal restoration only happens best-effort; abnormal exits can leave the tty altered.

Study notes:
- The monitor protocol is file-based through procfs, not through the existing control channel.
- Sorting and rendering are driven entirely by JSON keys visible in this file: `index`, `state`, `hits`, `min`, `avg`, `max`, `name`.
