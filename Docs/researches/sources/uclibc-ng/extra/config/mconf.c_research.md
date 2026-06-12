# Research: sources/uclibc-ng/extra/config/mconf.c

## Purpose
`mconf.c` is the classic `menuconfig` front end. It translates the parsed Kconfig menu tree into lxdialog menus, accepts keyboard-driven symbol edits, shows help/search results, and saves or loads `.config` files.

## Important APIs/Data Structures
Important static state includes `current_menu`, `child_count`, `single_menu_mode`, `show_all_options`, `save_and_exit`, `filename`, `and the subtitle trail list. Core functions are build_conf`, `conf`, `conf_choice`, `conf_string`, `conf_load`, `conf_save`, `search_conf`, `show_help`, `and handle_exit. struct search_data` links search jump keys to menus.

## Control Flow
`main` initializes locale, parses Kconfig, reads config, initializes lxdialog, then repeatedly calls `conf(&rootmenu, NULL)` until exit is confirmed. `build_conf` recursively creates lxdialog items from visible menu nodes. `conf` interprets `dialog_menu` return codes to enter submenus, toggle tristates, edit strings, search, save, load, or show help. Exit optionally writes the configuration.

## Dependencies
It depends on `lkc.h` for Kconfig core APIs and `lxdialog/dialog.h` for curses UI. It also uses `list.h` via `lkc.h` infrastructure for subtitle and jump-key lists.

## Integration Points
This file is the bridge between Kconfig symbols/menus and lxdialog widgets. It uses `menu_get_ext_help`, `sym_re_search`, `get_relations_str`, `conf_read`, `conf_write`, and symbol setter APIs.

## Risks
The UI protocol relies on numeric return codes from lxdialog. Recursive menu traversal uses mutable globals and `menu->data` for single-menu expansion state. `child_count` must be reset through `item_reset`/rebuild behavior; stale state could affect empty-menu handling.

## Test/Build Signals
Key signals are successful `make menuconfig`, correct navigation, tristate and string edits, choice selection, search jumps, alternate load/save, show-all mode, resize handling, and save-on-exit behavior.
