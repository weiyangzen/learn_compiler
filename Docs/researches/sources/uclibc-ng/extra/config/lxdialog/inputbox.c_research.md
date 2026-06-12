# Research: sources/uclibc-ng/extra/config/lxdialog/inputbox.c

## Purpose
`inputbox.c` implements a curses dialog for editing a single string value. It is used by menuconfig for string, integer, hexadecimal, load-file, save-file, and search prompts.

## Important APIs/Data Structures
The exported state is `char dialog_input_result[MAX_LEN + 1]`, `and the exported function is dialog_inputbox(...). Static print_buttons() draws Ok and Help buttons. Editing state is tracked with len`, `pos`, `show_x`, `and input_x`.

## Control Flow
The function copies the initial value into `dialog_input_result`, validates terminal size, lays out the prompt, input field, and buttons, then enters a key loop. While the input field is active, printable characters insert at the cursor, backspace deletes, and left/right move through a horizontally scrolled buffer. Tab and arrow keys cycle focus between the input field and buttons. Enter returns ok/help depending on focus; resize rebuilds the window.

## Dependencies
It depends on `dialog.h`, `curses input constants`, `isprint`, `and drawing helpers from util.c`.

## Integration Points
`mconf.c calls it from conf_string`, `conf_load`, `conf_save`, `and search_conf. Callers read the result from the global dialog_input_result`.

## Risks
The initial string is copied with `strcpy`, so callers must not pass data longer than `MAX_LEN`. Editing is byte-oriented and not multibyte aware. The global result buffer prevents concurrent dialogs.

## Test/Build Signals
Runtime checks should cover insertion, deletion, cursor movement, long values that scroll horizontally, Help return, Esc handling, resize, and invalid Kconfig value rejection by callers.
