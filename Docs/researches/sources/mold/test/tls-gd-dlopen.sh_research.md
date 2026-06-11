# Research: sources/mold/test/tls-gd-dlopen.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-gd-dlopen.sh`
Purpose: checks global-dynamic TLS in a dlopened DSO works for large TLS blocks. Important symbols/config: static TLS array `foo[10000]`, exported `get_foo`, executable uses `dlopen`/`dlsym` and expects `3 0 5`. Dependencies/integration: TLS dynamic allocation through `dlopen`. Risks/study notes: large array ensures nontrivial TLS image sizing.
