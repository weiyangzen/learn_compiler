# Research: sources/pkg-config/glib/glib/gnulib/printf-parse.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gnulib/printf-parse.c`
Implements `printf_parse()`, which scans a format string into `char_directives` plus an argument type table. Key logic handles positional arguments (`n$`), flags, `*` width/precision arguments, length modifiers (`h`, `l`, `L`, `j`, `z`/`Z`, `t`, optional `I64`), and maps conversions to `arg_type`; `REGISTER_ARG` grows the argument array and rejects ambiguous positional reuse with conflicting types. Dependencies are `printf-parse.h`, `printf-args.h`, libc allocation, and configuration macros controlling supported modifiers. Risks: parse failure frees allocated state and returns `-1`; unsupported wide/64-bit conversions error out at compile-time feature boundaries, so portability depends heavily on `config.h`.
