# Research: sources/llvm-project/llvm/test/Object/Inputs/generate_zos_archive.py

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/generate_zos_archive.py`
Purpose: generates z/OS archive fixtures programmatically, including valid and malformed EBCDIC archive/member/symbol-table encodings, instead of checking in opaque binaries. Important symbols/functions are `ASCII_TO_EBCDIC_TABLE`, `ascii_to_ebcdic`, `make_member_header`, `make_symtab`, `build_archive`, and CLI flags for malformed headers, truncated symbol tables, empty archives, and explicit member payloads; dependencies are only Python stdlib modules `argparse`, `struct`, `sys`, and `os`. Risk/study note: offsets and padding are computed in two passes because the `__.SYMDEF` body refers to member offsets; long names and even-byte padding are the key details to trace when studying failures.
