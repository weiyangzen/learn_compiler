# Research: sources/uclibc-ng/extra/config/lxdialog/yesno.c

## Purpose
`yesno.c` implements a simple two-button confirmation dialog for lxdialog, primarily used when menuconfig exits with unsaved changes.

## Important APIs/Data Structures
The exported function is `dialog_yesno(const char *title, const char *prompt, int height, int width)`. Static `print_buttons()` draws `Yes` and `No` buttons using the common lxdialog button renderer.

## Control Flow
The function validates terminal size, centers a dialog, draws the title and wrapped prompt, displays buttons, and reads keys. `y returns 0`, `n returns 1`, `tab/left/right toggles the active button`, `and space/enter returns the active button. Esc is filtered through on_key_esc`; resize rebuilds the dialog.

## Dependencies
It depends on `dialog.h`, `curses`, `and common helpers from util.c: draw_shadow`, `draw_box`, `print_title`, `print_autowrap`, `print_button`, `on_key_esc`, `and on_key_resize`.

## Integration Points
`mconf.c::handle_exit()` calls this dialog to ask whether to save changed configuration before leaving menuconfig.

## Risks
Return values are part of the caller protocol: `0` means yes and `1` means no. Small displays return `-ERRDISPLAYTOOSMALL`, which must be handled consistently. The dialog is modal and blocks until a recognized exit key is received.

## Test/Build Signals
Runtime checks should cover yes/no hotkeys, button cycling, Esc cancellation, resize, and too-small terminal behavior during exit.
