# Research: sources/uclibc-ng/extra/config/nconf.c

## Purpose
`nconf.c` implements the newer ncurses `nconfig` front end. It provides a menu/form/panel based interface with function-key commands, incremental menu search, symbol help, load/save, and Kconfig editing.

## Important APIs/Data Structures
Important globals include `main_window`, `curses_menu`, `curses_menu_items`, `k_menu_items`, `items_num`, `global_exit`, `and current_instructions. struct mitem stores display text`, `tag`, `user menu pointer`, `and visibility. Core functions include build_conf`, `conf`, `conf_choice`, `conf_string`, `search_conf`, `do_exit`, `setup_windows`, function-key handlers, and item helpers.

## Control Flow
`main` initializes locale, parses and reads Kconfig, starts curses, configures the menu library, creates windows, and enters `conf(&rootmenu)`. `build_conf` transforms visible menu nodes into curses `ITEM`s. `conf` posts the menu, processes navigation and special keys, and applies symbol actions. `do_match` handles inline search within the visible menu. Exit prompts to save when configuration changed.

## Dependencies
It depends on `lkc.h`, `nconf.h`, `curses`, `menu`, `panel`, `form headers`, `gettext`, `and shared GUI helpers from nconf.gui.c`.

## Integration Points
It consumes the same Kconfig APIs as `mconf`: symbol setters, menu visibility, help generation, search, config read/write, and message callbacks.

## Risks
The menu item array is capped at `MAX_MENU_ITEMS`. State is heavily global, so cleanup order matters. Search backspace mutates the pattern without an explicit empty check. Visibility and symbol recalculation are mixed into UI rebuilds.

## Test/Build Signals
Signals include successful `make nconfig`, minimum terminal-size enforcement, function keys F1-F9, menu navigation, inline search, choice and string editing, show-all toggling, load/save, resize, and exit-save behavior.
