# Research: sources/uclibc-ng/extra/config/kxgettext.c

## Purpose

`sources/uclibc-ng/extra/config/kxgettext.c` is the gettext message extractor for Kconfig menus.

## Important APIs and Data Structures

`escape`, `struct file_line`, `struct message`, `message list helpers`, `menu_build_message_list`, `message__print_*`, `menu__xgettext`, `and main`

## Control Flow

`main` parses a Kconfig file, recursively walks prompted menu nodes, records prompts and help text with source locations, escapes them as gettext strings, and prints a POT-style stream

## Dependencies

depends on `lkc.h`, parsed menu metadata, standard allocation/string/stdio APIs, and the `update-po-config` make target that combines extractor output

## Integration Points

integrates with `Makefile.kconfig`'s `update-po-config` target for localization of Kconfig prompts/help

## Risks

fixed-size escape buffers and linked-list ownership are risks for unusually large help text; duplicate-message merging must preserve all source locations

## Test and Build Signals

`make update-po-config` and direct `kxgettext <Kconfig>` output containing `msgid`/`msgstr` entries validate behavior
