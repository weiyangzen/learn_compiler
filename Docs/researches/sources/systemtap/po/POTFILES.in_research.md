# Research: sources/systemtap/po/POTFILES.in

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/po/POTFILES.in`
- Purpose: gettext extraction manifest enumerating project source files whose translatable strings should feed the POT catalog.
- Important content: includes parser files (`parse.cxx`, `parse.h`), runtime pieces (`staprun/*`), translator/elaborator code, tests, and helper utilities.
- Dependencies: consumed by gettext build rules in `po/Makefile.in.in` via `xgettext --files-from`.
- Integration role: defines the localization surface area; adding/removing files here directly changes which `_()`/`_F()` strings enter catalogs.
- Risks: omission silently drops strings from translation updates; inclusion of generated or non-message-heavy files increases churn/noise for translators.
- Study notes: this file is a quick map of user-facing subsystems because it lists nearly every source expected to emit translatable diagnostics.
