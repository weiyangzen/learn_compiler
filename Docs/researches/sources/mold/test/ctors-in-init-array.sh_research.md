# Research: sources/mold/test/ctors-in-init-array.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ctors-in-init-array.sh`
Purpose: regression for constructor/destructor ordering when legacy `.ctors*`/`.dtors*` sections coexist with GNU `constructor`/`destructor` attributes. Important symbols/config: explicit sectioned arrays `ctors65435`, `ctors65433`, `ctors`, `dtors*`, plus `init1/init2/fini1/fini2`; link uses `$CC -B.` and runtime output enforces exact init/fini sequence. Dependencies/integration: relies on `common.inc`, compiler section attributes, and `$QEMU`; validates mold’s init-array translation/sort rules. Risks/study notes: ordering semantics are subtle and ABI-sensitive; this script is a compact map of priority interactions between old and new ctor/dtor mechanisms.
