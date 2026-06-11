# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/verdef-section.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/verdef-section.yaml`
Purpose: regression test for `obj2yaml` dumping of ELF `SHT_GNU_verdef`. It checks default-field elision (`Info` omitted when equal to definition count; entry fields like `Version=1`, zeroed `Flags/Hash`, explicit `VDAux`) and validates failure paths for unsupported `vd_version != 1` and out-of-bounds `vd_aux`. Dependencies/integration: `yaml2obj`, `obj2yaml`, `FileCheck`, ELF `.dynstr` emission via `DynamicSymbols: []`. Risk/study note: this file documents current tool limitations, so behavior here is intentionally asymmetric between round-trip success and parse rejection.
