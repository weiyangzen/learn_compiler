# Research: sources/mold/test/arch-x86_64-note-property.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-note-property.sh`
Simple x86 note-property synthesis test. An object built with `-fcf-protection=branch` should yield `IBT` in notes, while one built with `-fcf-protection=none` should not. This exercises `NotePropertySection`.
