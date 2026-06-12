# Research: sources/uclibc-ng/extra/config/lxdialog/textbox.c

## Purpose
`textbox.c` implements a scrollable text viewer for help, README, search results, and other long menuconfig messages.

## Important APIs/Data Structures
The main API is `dialog_textbox(...)`, `which accepts a text buffer`, `optional key list`, `vertical and horizontal scroll pointers`, `and an optional update_text_fn callback. Static state includes hscroll`, `begin_reached`, `end_reached`, `page_length`, `buf`, `and page`.

## Control Flow
The function initializes scroll state, optionally seeks to a saved vertical scroll position, creates a bordered dialog and text subwindow, prints the current page, and loops on navigation keys. Home/end jump to top or bottom, arrows and vi-like keys move by line or column, page keys move by page, and caller-provided keys can terminate the dialog. Resize backs up and rebuilds the view.

## Dependencies
It depends on curses and lxdialog helpers for drawing, buttons, escape handling, and resize. The optional update callback must preserve newline and string terminator layout in the buffer.

## Integration Points
`mconf.c` uses this through `show_textbox_ext` and search result jump-key injection. `menu_get_ext_help` and `get_relations_str` provide the displayed text.

## Risks
The file uses global static state, so nested text boxes would conflict. Long lines are truncated at `MAX_LEN`. `print_position` divides by `strlen(buf)`, so an empty buffer could cause a divide-by-zero path.

## Test/Build Signals
Runtime signals include help viewing, search result jumping, saved scroll restoration, horizontal scrolling, resize behavior, and clean exit via Enter, Esc, `q`, or custom keys.
