# Research: sources/llvm-project/llvm/tools/obj2yaml/archive2yaml.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/obj2yaml/archive2yaml.cpp`
Purpose: converts Unix archive (`ar`) files into YAML.

Important symbols/configuration:
- `ArchiveDumper::dump` verifies archive magic, then iterates fixed-size `ArchiveHeader` records and member payloads.
- Stores raw header fields (`Name`, `LastModified`, `UID`, `GID`, `AccessMode`, `Size`, `Terminator`) into `ArchYAML::Archive::Child::Fields`.
- Captures member content and optional padding byte for odd-sized members.

Dependencies/integration:
- Uses `llvm/ObjectYAML/ArchiveYAML.h` and magic detection helpers.
- `archive2yaml` wraps the dumper and serializes with `yaml::Output`.

Risks:
- Uses `reinterpret_cast` to parse the header directly from the buffer; correctness depends on the file layout matching the packed struct shape.
- Only “regular archives” beginning with `!<arch>\n` are supported.
- Member name/string-table conventions beyond the raw header fields are not interpreted here.

Study notes:
- The dumper is deliberately structural: it preserves archive bytes rather than reconstructing higher-level semantics.
