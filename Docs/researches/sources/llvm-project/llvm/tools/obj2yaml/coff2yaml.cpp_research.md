# Research: sources/llvm-project/llvm/tools/obj2yaml/coff2yaml.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/obj2yaml/coff2yaml.cpp`
Purpose: converts COFF/PE objects into YAML, including sections, relocations, symbols, and several debug subsection forms.

Important symbols/configuration:
- `COFFDumper` collects optional PE header data, file header fields, sections, and symbols into `COFFYAML::Object`.
- `initializeFileAndStringTable` scans `.debug$S` to seed CodeView checksum/string references.
- `dumpSections` records raw section headers/data and decodes `.debug$S/.debug$T/.debug$P/.debug$H` into specialized YAML when present.
- `dumpSymbols` handles regular symbol fields plus auxiliary records for functions, line info, weak externals, file records, section definitions, and CLR tokens.

Dependencies/integration:
- Uses `llvm/Object/COFF.h`, `llvm/ObjectYAML/COFFYAML.h`, and CodeView YAML converters.
- Symbol uniqueness tracking decides whether relocations reference symbols by name or table index.

Risks:
- Extensive `reinterpret_cast` use for auxiliary symbol records assumes object-file layout correctness.
- Unknown auxiliary symbol kinds hit `llvm_unreachable`.
- Section alignment is reconstructed from header bits; malformed headers could produce surprising values.

Study notes:
- This converter is a good map of which COFF constructs LLVM considers first-class in YAML round-tripping.
