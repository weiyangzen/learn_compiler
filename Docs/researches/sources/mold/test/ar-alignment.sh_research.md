# Research: sources/mold/test/ar-alignment.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/ar-alignment.sh`
Exercises archive member parsing when one member has an extra trailing byte. It archives two objects and links through the archive, ensuring member alignment/offset handling is robust. Risk is malformed archive offset math causing skipped or corrupted members.
