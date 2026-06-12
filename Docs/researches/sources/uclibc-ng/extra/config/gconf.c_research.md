# Research: sources/uclibc-ng/extra/config/gconf.c

## Purpose

`sources/uclibc-ng/extra/config/gconf.c` is the GTK/Glade graphical Kconfig frontend.

## Important APIs and Data Structures

GTK widgets/models, view modes, option modes, tree column enums, callbacks for save/load/view/toggle actions, `display_tree`, `display_list`, `fill_row`, `change_sym_value`, `fixup_rootmenu`, `main`, `and conf_changed`

## Control Flow

`main` initializes locale and GTK/Glade, locates the `.glade` UI file, parses Kconfig, reads current config, initializes tree models/views, displays the selected view, then reacts to user callbacks that mutate symbols and save config data

## Dependencies

depends on `lkc.h`, `images.c`, GTK 2, libglade, GLib/GDK, gettext, and confdata/symbol/menu APIs

## Integration Points

provides the optional `gconfig` target from `Makefile.kconfig`, sharing the same Kconfig state and write path as text frontends

## Risks

GUI code is host-dependency-sensitive and tightly coupled to column indices and Glade widget names; stale UI resources or symbol state callbacks can make values appear wrong or unsaved

## Test and Build Signals

`make gconfig` with GTK/libglade development packages and interactive save/load/toggle smoke tests are the core signals
