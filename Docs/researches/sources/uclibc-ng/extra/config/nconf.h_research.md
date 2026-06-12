# Research: sources/uclibc-ng/extra/config/nconf.h

## Purpose
`nconf.h` is the shared header between `nconf.c` and `nconf.gui.c`. It declares curses dependencies, UI attribute identifiers, function-key identifiers, and helper prototypes.

## Important APIs/Data Structures
The main data structures are `attributes_t`, which enumerates visual roles such as menu foreground, dialog text, input field, and function-key highlight, and `function_key`, which maps F1-F9 roles such as help, save, load, search, and exit. It declares the global `attributes[]` table and GUI helper APIs.

## Control Flow
The header has no executable flow. It establishes the common type and function contracts used by the nconfig front end and its helper module.

## Dependencies
It includes standard C headers, locale/gettext-related headers through users, curses core plus `menu.h`, `panel.h`, `and form.h`, `and a local "ncurses.h" wrapper. It defines GNU C min and max` statement-expression macros.

## Integration Points
`nconf.c` includes this header to call dialog helpers and refer to function key constants. `nconf.gui.c` includes it to define the helper functions and `attributes` table.

## Risks
The `min` and `max` macros evaluate through GNU extensions and can conflict with other definitions. The global `attributes` table must be initialized by `set_colors` before use. Function-key numeric values are coupled to `KEY_F(...)` calls and shortcut digits.

## Test/Build Signals
Compilation of `nconf.c` and `nconf.gui.c` verifies header consistency. Runtime validation should confirm all declared helpers are linked and the F-key labels/actions match.
