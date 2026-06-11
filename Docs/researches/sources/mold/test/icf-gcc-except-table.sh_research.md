# Research: sources/mold/test/icf-gcc-except-table.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/icf-gcc-except-table.sh`
Purpose: regression that safe ICF can fold duplicate `.gcc_except_table` sections emitted by GCC templates. Important symbols/config: template `X<T>::raise()` instantiated twice; link with `-icf=safe --print-icf-sections` should report removal of `.gcc_except_table` from `a.o`. Dependencies/integration: C++ EH metadata + safe ICF interaction. Risks/study notes: targets with EH/branch peculiarities are skipped.
