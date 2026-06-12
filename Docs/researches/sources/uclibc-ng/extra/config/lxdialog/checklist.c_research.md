# Research: sources/uclibc-ng/extra/config/lxdialog/checklist.c

## Purpose
`checklist.c` implements the lxdialog radiolist/checklist widget used to choose one option from a set, especially Kconfig choice menus.

## Important APIs/Data Structures
The exported function is `dialog_checklist(const char *title`, `const char *prompt`, `int height`, `int width`, `int list_height). It uses global item-list functions from dialog.h: item_foreach`, `item_set`, `item_str`, `item_is_tag`, `item_is_selected`, `and item_set_selected. Static layout state includes list_width`, `check_x`, `and item_x`.

## Control Flow
The function finds the initially active item, validates terminal size, creates a centered dialog and subwindow, prints prompt text, list items, arrows, and buttons, then enters a key loop. Arrow keys and `+`/`-` move or scroll. Space, enter, or `s` selects the current item; `h` or `?` selects and returns the help button result. Resize tears down windows and restarts layout.

## Dependencies
It depends on curses, `dialog.h`, `and util.c drawing helpers such as draw_box`, `draw_shadow`, `print_title`, `print_autowrap`, `print_button`, `on_key_esc`, `and on_key_resize`.

## Integration Points
`mconf.c` calls this from `conf_choice()` to present visible choice values and then applies the selected symbol with `sym_set_tristate_value`.

## Risks
Item labels are truncated to fit and copied into heap buffers without checking allocation failure. The widget assumes the global item list is already populated and stable. Very small displays return `-ERRDISPLAYTOOSMALL`, which callers must handle.

## Test/Build Signals
Build requires curses headers and the lxdialog utility objects. Runtime signals include navigating choices, help selection, resize handling, and correct single-item selection state after return.
