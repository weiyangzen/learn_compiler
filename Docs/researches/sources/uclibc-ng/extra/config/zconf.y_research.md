# Research: sources/uclibc-ng/extra/config/zconf.y

## Purpose
This bison/yacc grammar parses Kconfig language into the menu, symbol, property, and expression graph used by uClibc configuration tools. It also drives parse initialization, dependency validation, and optional dumping of normalized Kconfig content.

## Important APIs/Data Structures
The parser union carries strings, files, symbols, expressions, menus, and keyword IDs. Global `symbol_hash` stores all symbols; `current_menu` and `current_entry` track parser insertion points. Public functions include `conf_parse` and `zconfdump`.

Grammar actions call menu/symbol APIs such as `menu_add_entry`, `menu_end_entry`, `menu_add_menu`, `menu_end_menu`, `menu_add_prompt`, `menu_set_type`, `menu_add_expr`, `menu_add_symbol`, `menu_add_option`, `menu_add_dep`, `and menu_add_visibility. Expressions are built with expr_alloc_symbol`, `expr_alloc_comp`, `expr_alloc_one`, `and expr_alloc_two`.

## Control Flow
`conf_parse` starts scanning, initializes built-in symbols and menus, creates the auto modules symbol, invokes `zconfparse`, supplies a default `MODULES` property if needed, expands the root prompt, finalizes menus, then checks every symbol for recursive dependencies.

The grammar recognizes `mainmenu`, `config`, `menuconfig`, `choice`, `menu`, `if`, `comment`, `source`, `help`, `depends on`, `prompts`, `defaults`, `selects`, `ranges`, `visibility`, `and symbol options. End-token validation ensures endmenu`, `endchoice`, `and endif` match the current block and file.

## Dependencies
This file includes `lkc.h`, `zconf.hash.c`, `zconf.lex.c`, `and implementation files util.c`, `confdata.c`, `expr.c`, `symbol.c`, `and menu.c`, producing a combined parser translation unit. It depends on the generated lexer tokens and gperf keyword table.

## Integration Points
Configuration front ends call `conf_parse` before reading/writing config data or displaying menus. `source` statements enter `zconf_nextfile`; help statements enter scanner help mode. `zconfdump` traverses `rootmenu` and emits a textual representation of parsed symbols, properties, menus, comments, and dependencies.

## Risks
The grammar has an expected conflict count (`%expect 30`), so changes require careful conflict review. Because it includes several `.c` files directly, compile order and global symbol assumptions matter. Missing or mismatched end tokens cause diagnostics and may leave menu state inconsistent until destructor cleanup.

## Test/Build Signals
Signals include successful bison generation or use of shipped parser output, no unexpected parser conflicts, successful `conf_parse on top-level Kconfig input`, `and zero zconfnerrs. Useful runtime checks include nested menu/choice/if parsing`, `source inclusion`, `option env`, `dependency cycle detection`, `and normalized output from zconfdump`.
