# Research: sources/pkg-config/glib/glib/gmarkup.h

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmarkup.h`
- Declares the public API and contracts for the lightweight markup parser/writer.
- Important symbols: `GMarkupError`, `GMarkupParseFlags`, opaque `GMarkupParseContext`, callback vtable `GMarkupParser`, escape helpers, subparser push/pop, and `GMarkupCollectType` for attribute extraction.
- Dependencies are limited and deliberate: `gerror.h` for `GError`, `gslist.h` for exposing the element stack, and GLib visibility/version macros for ABI control.
- Integration role: this header defines the stable ABI surface that `gmarkup.c` implements. The callback signatures and flags here determine how applications integrate custom semantic parsing on top of the generic tokenizer/state machine.
- Risks: callers must honor lifetime and control-flow rules documented here, especially that parser callbacks may raise errors and that `push()`/`pop()` must be paired across matching element boundaries.
- Study notes: the header makes clear that passthrough handling is a first-class part of the API, and that `g_markup_collect_attributes()` is intended to reduce repetitive validation logic in `start_element` handlers.
