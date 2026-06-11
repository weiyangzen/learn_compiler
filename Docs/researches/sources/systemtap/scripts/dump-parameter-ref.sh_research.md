# Research: sources/systemtap/scripts/dump-parameter-ref.sh

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/dump-parameter-ref.sh`
- Purpose: helper script to find DWARF variables/formal parameters whose location expressions use `DW_OP_GNU_parameter_ref`.
- Important symbols/configuration: invokes `dwgrep` on the input binary and runs an inline query selecting `TAG_subprogram` children with matching `AT_location` elements.
- Dependencies: requires `dwgrep`; no defensive checks are present.
- Integration role: offline analysis/debugging aid for DWARF features relevant to parameter-reference support.
- Risks/study notes: output is purely textual; script assumes the queried DWARF shape exists and does not validate tool availability.
