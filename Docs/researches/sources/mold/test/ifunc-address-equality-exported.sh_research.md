# Research: sources/mold/test/ifunc-address-equality-exported.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-address-equality-exported.sh`
Purpose: checks function-address equality for an exported IFUNC referenced through a shared library helper. Important symbols/config: exe defines IFUNC `foo` resolved to `real_foo`, DSO provides `get_foo`; runtime expects printed pointers identical and output `foo`. Dependencies/integration: IFUNC + export + inter-DSO function-pointer canonicalization. Risks/study notes: Clang is skipped due to a known miscompile.
