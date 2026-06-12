# Research: sources/uclibc-ng/extra/config/menu.c

## Purpose
`menu.c` builds, finalizes, validates, and queries the Kconfig menu tree. It is core logic shared by text and graphical configuration front ends.

## Important APIs/Data Structures
It defines global `struct menu rootmenu`, `file_list`, `and current_file. Construction APIs include _menu_init`, `menu_add_entry`, `menu_add_menu`, `menu_end_menu`, `dependency/visibility/property adders`, `menu_add_option`, `and menu_set_type. Query/report APIs include menu_finalize`, `menu_is_visible`, `menu_is_empty`, `menu_get_prompt`, `menu_get_parent_menu`, `get_symbol_str`, `get_relations_str`, `and menu_get_ext_help`.

## Control Flow
Parsing code calls the add functions to append entries under `current_menu`. `menu_finalize` recursively propagates parent dependencies, transforms expressions, handles choices, records reverse dependencies for `select`, flattens promptless containers, and emits warnings. UI code later calls visibility and help functions to display menus and symbol relations.

## Dependencies
It depends on `lkc.h`, expression helpers, symbol/property APIs, parser globals such as `zconf_lineno`, and utility allocation/string functions. Search jump output uses `struct list_head`.

## Integration Points
`mconf.c`, `nconf.c`, `and qconf.cc` call menu query APIs for navigation, help, search, visibility, and parent-menu resolution.

## Risks
Expression trees are copied and transformed to avoid shared mutation, but incorrect ownership would corrupt dependencies. Choice finalization has many invariants around prompts, defaults, and tristate propagation. Visibility calculation has side effects through `sym_calc_value`.

## Test/Build Signals
Good signals include warning output for malformed Kconfig input, correct menu visibility after dependency changes, accurate search relation text, valid choice behavior, and stable help text in all front ends.
