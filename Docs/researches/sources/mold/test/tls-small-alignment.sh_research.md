# Research: sources/mold/test/tls-small-alignment.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-small-alignment.sh`
Purpose: checks small-alignment TLS still works when preceded by odd non-TLS input. Important symbols/config: dummy `.text` byte object, `_Thread_local char x = 42`, executable and DSO consumer variants both print `42`. Dependencies/integration: TLS placement robustness with unusual preceding sections. Risks/study notes: complements large-alignment tests.
