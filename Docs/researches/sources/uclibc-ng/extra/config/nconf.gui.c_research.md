# Research: sources/uclibc-ng/extra/config/nconf.gui.c

## Purpose
`nconf.gui.c` contains reusable ncurses UI helpers for `nconf.c`: color setup, centered text, text measurement, modal button dialogs, input boxes, refresh ordering, and scrollable help windows.

## Important APIs/Data Structures
It defines the global `attributes[ATTR_MAX+1] table declared in nconf.h. Public functions include set_colors`, `print_in_middle`, `get_line_no`, `get_line`, `get_line_length`, `fill_window`, `btn_dialog`, `dialog_inputbox`, `refresh_all_windows`, `and show_scroll_win`.

## Control Flow
`set_colors` initializes curses color pairs and assigns attribute styles, falling back to monochrome attributes if needed. Dialog helpers create windows, derived windows, menus, pads, and panels, process key loops, return selected buttons or input text, then free UI resources. Scroll windows copy from a pad into a bordered window while tracking horizontal and vertical offsets.

## Dependencies
It depends on `nconf.h`, curses, menu, panel, form support, and `min`/`max` macros from the header. It uses dynamic allocation through `realloc` for input buffer growth.

## Integration Points
`nconf.c` calls these helpers for all modal prompts, help text, search results, load/save dialogs, and full-screen refresh after panel changes.

## Risks
Several window dimensions derive directly from text width and terminal size; very long lines can create large pads. `fill_window` uses variable-length stack buffers sized by window width. `dialog_inputbox` assumes `init` is non-null and that `result_len/resultp` are initialized.

## Test/Build Signals
Runtime signals include color rendering, button selection, Esc handling, text input editing, horizontal/vertical help scrolling, panel refresh order, and usable dialogs on small but supported terminals.
