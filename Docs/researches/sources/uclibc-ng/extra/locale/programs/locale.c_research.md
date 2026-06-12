# Research: sources/uclibc-ng/extra/locale/programs/locale.c

## Purpose
This file implements the uClibc `locale` command. It lists available locales, lists charmaps, prints current locale environment/category state, and prints selected locale category or keyword values through `nl_langinfo`.

## Important APIs/Data Structures
The central local type is `locale_entry`, `a packed view of generated locale records from __locale_mmap. struct category and nested struct cat_item describe category IDs`, `keyword names`, `standard/optional status`, `value type`, `and cardinality bounds. categories.def is included as an X-macro to build the descriptor arrays. Important helpers include find_at`, `find_locale_string`, `list_locale`, `list_charmaps`, `print_item`, `show_info`, `show_locale_vars`, `and argp_parse`.

## Control Flow
`main parses options`, `dispatches -a to list_locale`, `-m to list_charmaps`, `-h to usage`, `prints locale variables when no keywords are requested`, `otherwise iterates positional names through show_info. show_info first matches category names`, `then item names; print_item` formats values according to the descriptor value type.

## Dependencies
It uses `<langinfo.h>`, `<locale.h>`, `getopt or getopt_long`, `generated bits/uClibc_locale.h`, `and global uClibc locale internals such as __locale_mmap and __global_locale`.

## Integration Points
The file integrates generated locale tables with the user-facing `locale` utility. `categories.def` determines the keyword surface, while `nl_langinfo` supplies values.

## Risks
The code reads compact generated locale records with manual offsets and fixed output buffers; mismatched table layout or unexpectedly long codeset/modifier names could corrupt output. `word` printing type-puns a `char *` as an unsigned int, which is ABI-sensitive.

## Test/Build Signals
Build requires locale support and the generated locale mmap declarations. Useful runtime checks are `locale`, `locale -a`, `locale -m`, `and keyword/category queries such as locale -ck LC_MONETARY`.
