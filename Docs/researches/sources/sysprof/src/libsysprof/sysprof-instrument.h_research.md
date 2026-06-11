# Research: sources/sysprof/src/libsysprof/sysprof-instrument.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-instrument.h`
- Purpose: minimal public base type declaration for instruments.
- Key symbols: manual type macros and `sysprof_instrument_get_type()`.
- Dependencies/integration: subclasses expose concrete constructors elsewhere; header intentionally hides private virtual methods.
- Risks/study notes: public surface is intentionally narrow; almost all operational behavior is private/internal.
