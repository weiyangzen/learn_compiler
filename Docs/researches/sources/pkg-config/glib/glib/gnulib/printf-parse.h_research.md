# Research: sources/pkg-config/glib/glib/gnulib/printf-parse.h

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gnulib/printf-parse.h`
Declares the parsed-format structures and parser entry point for the gnulib formatter. `char_directive` records source spans, parsed flag bits, width/precision spans or argument indexes, normalized conversion character, and the resolved argument index; `char_directives` adds directive count plus max literal width/precision lengths used later to size temporary format buffers. It depends on `printf-args.h` and also renames `printf_parse` into a private GLib gnulib namespace. Study note: the header makes clear that parsing is not just syntactic; it also precomputes the required argument type vector.
