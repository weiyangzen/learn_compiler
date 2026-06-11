# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/lc-ident.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/lc-ident.yaml`
Purpose: ensure unknown/legacy-ish load command payloads can be preserved as opaque bytes via `PayloadBytes`. Important symbols are `LC_IDENT`, `cmdsize`, and the exact 8-byte payload. Integration role is coverage for generic load-command passthrough logic rather than semantic decoding.
