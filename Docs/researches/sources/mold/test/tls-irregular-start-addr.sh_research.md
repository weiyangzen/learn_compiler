# Research: sources/mold/test/tls-irregular-start-addr.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-irregular-start-addr.sh`
Purpose: checks TLS still works when `.tdata` starts at irregular addresses and with/without relaxation. Important symbols/config: `_Thread_local char x1 = 42`, section starts at `0x100001` and `0x10000f`; all PIE variants must print `42`. Dependencies/integration: TLS offset calculation robustness. Risks/study notes: valuable for custom linker-script/section-placement scenarios.
