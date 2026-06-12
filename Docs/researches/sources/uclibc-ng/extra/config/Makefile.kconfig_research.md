# Research: sources/uclibc-ng/extra/config/Makefile.kconfig

## Purpose

`sources/uclibc-ng/extra/config/Makefile.kconfig` is the shared Kconfig frontend target and host-tool rules.

## Important APIs and Data Structures

targets for `config`, `menuconfig`, `nconfig`, `xconfig`, `gconfig`, `oldconfig`, `silentoldconfig`, defconfig modes, gettext extraction, object lists for Kconfig frontends, and Qt/GTK/ncurses probing variables

## Control Flow

maps public make targets to `conf` command-line modes, conditionally adds host programs, probes GUI/curses dependencies, generates moc/glade helper files, and declares clean artifacts

## Dependencies

depends on host compiler/linker variables, `check-lxdialog.sh`, `local check.sh`, `pkg-config`, Qt/GTK/ncurses development files, lexer/parser generated sources, and the Kconfig input file

## Integration Points

connects uClibc's top-level configuration targets to the imported Linux Kconfig implementation and optional graphical frontends

## Risks

dependency probes can fail differently across hosts; changing command-line modes can desynchronize top-level aliases from `conf.c`

## Test and Build Signals

`make config`, `make menuconfig`, `make olddefconfig`, `make randconfig`, and GUI frontend builds when dependencies are installed are the main signals
