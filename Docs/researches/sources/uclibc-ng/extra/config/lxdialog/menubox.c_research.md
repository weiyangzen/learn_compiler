# Research: sources/uclibc-ng/extra/config/lxdialog/menubox.c

## Purpose
`menubox.c` implements the main lxdialog menu widget used by `mconf` to navigate Kconfig menus and trigger symbol actions.

## Important APIs/Data Structures
The exported function is `dialog_menu(const char *title, const char *prompt, const void *selected, int *s_scroll)`. Static helpers print items, arrows, and buttons and apply scrolling. It consumes the global dialog item list, where item tags and data pointers map UI rows back to `struct menu` entries.

## Control Flow
The widget sizes itself from the terminal, creates a dialog plus menu subwindow, restores the saved scroll position if valid, prints visible items, then loops over keyboard input. It supports hotkeys, arrows, page up/down, tab/left/right button selection, direct tristate commands, help, search, save/load, show-all toggle, resize, and escape.

## Dependencies
It depends on curses and the common lxdialog helpers in `dialog.h` and `util.c`, especially item-list APIs and `first_alpha`.

## Integration Points
`mconf.c::conf()` builds the item list and interprets return codes from this function: buttons return `0` through `4`, symbol actions return `5` through `10`, and `KEY_ESC` exits.

## Risks
Return values are numeric protocol values shared implicitly with `mconf.c`; changing them would break command handling. The code assumes item strings are bounded by `MAXITEMSTR` and truncates display text. Scroll preservation depends on caller-owned `s_scroll`.

## Test/Build Signals
Signals include successful `menuconfig` navigation, correct hotkey behavior, page scrolling, return codes for `y/n/m/space/search/show-all`, and stable resize recovery.
