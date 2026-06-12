# Research: sources/uclibc-ng/extra/config/lxdialog/util.c

## Purpose
`util.c` provides shared lxdialog infrastructure: color themes, dialog lifecycle, drawing primitives, subtitle rendering, escape/resize handling, and the global item-list implementation.

## Important APIs/Data Structures
It defines global `struct dialog_info dlg`, `saved_x`, `saved_y`, `and the item-list globals item_cur`, `item_nil`, `and item_head. Public helpers include init_dialog`, `end_dialog`, `dialog_clear`, `print_title`, `print_autowrap`, `print_button`, `draw_box`, `draw_shadow`, `first_alpha`, `on_key_esc`, `on_key_resize`, `and all item_*` functions.

## Control Flow
Initialization starts curses, captures cursor position, validates minimum screen size, selects a color theme from `MENUCONFIG_COLOR`, and clears the screen. Widgets call drawing helpers and item-list functions. `item_reset` frees the current list; `item_make` appends nodes; selection/data/tag helpers mutate the current node. `end_dialog` restores the cursor and leaves curses mode.

## Dependencies
It depends on curses, environment variables, `dialog.h`, and libc allocation/string functions. Theme setup depends on terminal color support.

## Integration Points
Every lxdialog widget uses these helpers. `mconf.c` relies on initialization, subtitles, item storage, escape filtering, and terminal resize refresh.

## Risks
The item list is global and manually allocated, so callers must reset between menus. Some allocation calls are unchecked. `print_autowrap` copies prompts into a fixed `MAX_LEN` buffer with `strcpy`. Theme color-pair count assumes enough curses color pairs.

## Test/Build Signals
Signals include successful curses startup on supported terminals, correct color theme selection, no leaks or stale rows across menu rebuilds, correct subtitle trail rendering, and reliable Esc and resize behavior.
