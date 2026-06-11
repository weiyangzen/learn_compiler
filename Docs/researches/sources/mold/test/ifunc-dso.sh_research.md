# Research: sources/mold/test/ifunc-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-dso.sh`
Purpose: verifies shared objects can export IFUNC symbols correctly. Important symbols/config: `c.so` contains IFUNC `foobar`, dynsym type must read `IFUNC`/OS-specific equivalent, executable calling it prints “Hello world”. Dependencies/integration: shared-library IFUNC ABI regression. Risks/study notes: symbol-type display varies by toolchain/readelf version.
