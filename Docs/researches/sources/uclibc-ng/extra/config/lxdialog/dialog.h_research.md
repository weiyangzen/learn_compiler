# Research: sources/uclibc-ng/extra/config/lxdialog/dialog.h

## Purpose
`dialog.h` is the shared interface for the lxdialog curses widgets used by `mconf`. It centralizes curses compatibility, color/theme state, global dialog state, item-list APIs, widget prototypes, and minimum terminal sizes.

## Important APIs/Data Structures
Key structures are `struct dialog_color`, `struct subtitle_list`, `struct dialog_info`, `struct dialog_item`, `and struct dialog_list. It declares global dlg`, `dialog_input_result`, `and saved cursor coordinates. It exposes item builders and selectors`, `generic key handlers`, `lifecycle functions init_dialog and end_dialog`, `drawing helpers`, `and widget APIs such as dialog_yesno`, `dialog_msgbox`, `dialog_textbox`, `dialog_menu`, `dialog_checklist`, `and dialog_inputbox`.

## Control Flow
The header itself is declarative. It establishes shared constants and function contracts so each widget can use common item storage, color attributes, escape handling, resize handling, and drawing primitives.

## Dependencies
It depends on system headers, optional gettext, and a build-supplied `CURSES_LOC` include. It provides fallbacks for missing ACS line-drawing constants and compatibility handling for older ncurses.

## Integration Points
All lxdialog C files include this header. `mconf.c` also includes it directly to initialize the dialog system and call widgets.

## Risks
The misspelled minimum-size constants such as `CHECKLIST_HEIGTH_MIN` are part of the local API. Global mutable state means widgets are not reentrant. `CURSES_LOC` must be set by build flags, usually from `check-lxdialog.sh`.

## Test/Build Signals
Compiling all lxdialog objects is the main build signal. Runtime menuconfig tests should cover color setup, subtitles, dialog layout, text boxes, menus, input boxes, and terminal resize paths.
