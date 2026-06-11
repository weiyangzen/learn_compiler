# Research: sources/sysprof/contrib/elfparser/elfparser.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/contrib/elfparser/elfparser.h`
- Purpose: C API for the internal ELF parser and symbol lookup helpers.
- Key symbols/config: constructors from raw data, mmap, or filename; query APIs for debug link, build-id, frame sections, CRC32, symbol lookup/name/address/range; fallback `NT_GNU_BUILD_ID` define.
- Dependencies/integration: GLib types and `GMappedFile`; the comments define “file coordinates” for address lookup, which is important for callers feeding sampled instruction addresses.
- Risks/study notes: exposed `ElfSym` stays opaque and parser-owned; callers must preserve parser lifetime while using returned symbol pointers.
