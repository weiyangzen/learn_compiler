# Research: sources/llvm-project/llvm/test/MC/Hexagon/solo-axok.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/solo-axok.s`
Negative packet test for solo-only instruction constraints on older `hexagonv55`. The mixed packet includes `l2fetch` and other instructions and expects an “Instruction can only …” error, integrating as packet-slot/solo legality coverage. Risk is abbreviated expected text, but the intent is clear: catch isSoloAX misuse.
