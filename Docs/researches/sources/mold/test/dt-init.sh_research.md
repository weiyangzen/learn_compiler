# Research: sources/mold/test/dt-init.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dt-init.sh`
Purpose: validates explicit `-init`/`-fini` dynamic tags on DSOs. Important symbols/config: `c.so` has plain functions, `d.so` linked with `-init,init -fini,fini`; runtime output distinguishes tagged vs untagged DSO. Dependencies/integration: multiple arch/libc skips because init/fini support varies. Risks/study notes: good study case for DT_INIT/DT_FINI vs ordinary exported functions.
