# Research: sources/mold/test/ifunc-address-equality.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-address-equality.sh`
Purpose: similar address-equality regression for local and imported IFUNC references without a DSO export boundary. Important symbols/config: IFUNCs `foo` and `bar`, helper functions `get_foo/get_bar`; runtime checks each pair of pointers match and there is no `TEXTREL`. Dependencies/integration: tests canonical IFUNC call/address handling in executable links. Risks/study notes: `TEXTREL` absence is a key correctness signal.
