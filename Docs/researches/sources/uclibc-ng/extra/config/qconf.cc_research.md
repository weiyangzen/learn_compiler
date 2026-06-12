# Research: sources/uclibc-ng/extra/config/qconf.cc

## Purpose
`qconf.cc` implements the Qt graphical Kconfig front end. It presents menus and symbols in tree/list widgets, edits values, displays rich help/debug information, searches symbols, and loads/saves configuration files.

## Important APIs/Data Structures
Major classes implemented here are `ConfigSettings`, `ConfigItem`, `ConfigLineEdit`, `ConfigList`, `ConfigView`, `ConfigInfoView`, `ConfigSearchWindow`, `and ConfigMainWindow. Static globals include configApp`, `configSettings`, `and ConfigMainWindow::saveAction. The file also uses image assets from images.c and generated Qt meta-object code from qconf.moc`.

## Control Flow
`main` creates `QApplication`, parses Kconfig, marks root menus, reads config, creates `ConfigMainWindow`, and enters the Qt event loop. Widget event handlers translate keyboard/mouse actions into symbol toggles, string edits, menu navigation, or selection changes. Signal/slot wiring keeps menu lists, config lists, and help views synchronized. Save state is enabled by the Kconfig changed callback.

## Dependencies
It depends on Qt 3 or Qt 4 compatibility classes, `lkc.h`, gettext, Kconfig expression/menu/symbol APIs, and generated resources.

## Integration Points
`qconf shares the same Kconfig core as the curses front ends: conf_parse`, `conf_read`, `conf_write`, `menu_is_visible`, `sym_* setters`, `menu_get_ext_help`, `and sym_re_search`.

## Risks
The code targets legacy Qt APIs and Qt3 support classes, so build compatibility depends on the available Qt environment. `saveConfigAs` obtains a file name but calls `saveConfig()` without passing that name. Menu pointers are stored in `menu->data` as linked `ConfigItem` lists, so lifecycle cleanup is important.

## Test/Build Signals
Signals include successful `make xconfig`/qconf build with Qt, visible split/single/full modes, symbol toggling, string editing, search results, help/debug links, settings persistence, load/save, and save prompt on close.
