# Research: sources/pahole/dutil.c

## Purpose
`dutil.c` provides shared utility implementations for allocation, nullable freeing, ordered string sets, ELF section lookup, and lowercase conversion. These helpers are used by several pahole tools and loaders.

## Important APIs/Data Structures
- Memory helpers: `zalloc(size_t size)` and `__zfree(void **ptr)`.
- String-set helpers: `str_node__new`, `__strlist__add`, `strlist__add`, `strlist__load`, `strlist__new`, `strlist__delete`, `strlist__remove`, and `strlist__has_entry`.
- ELF helpers: `elf_section_by_name` and `elf_section_by_idx`.
- String helper: `strlwr`.
- `strlist` combines an rb-tree for lookup with a list preserving insertion order.

## Control Flow
String-list insertion searches the rb-tree by `strcmp`, rejects duplicates with `-EEXIST`, allocates a node, links it into the rb-tree, stores optional `priv`, and appends it to the insertion-order list. Deletion walks the rb-tree in order and removes each node from both structures. File loading reads lines, strips the trailing newline, and inserts each entry. ELF lookup by name iterates sections and compares names from the section-header string table; lookup by index retrieves the section and optionally resolves its name.

## Dependencies
The file depends on `dutil.h`, ctype, errno, stdio, stdlib, string, libelf/GElf APIs, and the local rb-tree/list implementations included through the header.

## Integration Points
`strlist` is used in `codiff.c` for duplicate struct printing and in `ctracer.c` for blacklists. `elf_section_by_name` is used by `ctracer.c` to locate `.init.text`, while `elf_section_by_idx` is used by `btf_encoder.c` to index ELF sections for variable/datasec emission. `zalloc`/`zfree` are widely used by loaders and encoders in this subset.

## Risks
`strlist__load` assumes each line has at least one trailing character and unconditionally removes the last byte, so files without final newlines can lose a character. `strlist__has_entry` does not guard against a `NULL` list pointer. `strlwr` calls `tolower` on plain `char`, which is undefined for negative signed chars outside EOF. ELF helpers return `NULL` on missing section names without detailed diagnostics.

## Test/Build Signals
Build requires libelf/GElf and local rb-tree/list headers. Unit-level signals include duplicate insertion returning `-EEXIST`, ordered iteration matching insertion order, successful lookup/removal, proper duplicate-string ownership behavior, and correct ELF section name/index resolution on a known object file.
