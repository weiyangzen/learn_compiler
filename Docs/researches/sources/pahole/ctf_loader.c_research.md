# Research: sources/pahole/ctf_loader.c

## Purpose
`ctf_loader.c` loads Compact C Type Format data from an ELF/object file into pahole's internal CU model. It reconstructs functions, types, variables, and layout metadata from CTF headers/sections and symbol tables.

## Important APIs/Data Structures
- Public loader: `ctf__load_file(struct cus *cus, struct conf_load *conf, const char *filename)`.
- Debug-format registration: `struct debug_fmt_ops ctf__ops` with `.name = "ctf"`, `.load_file = ctf__load_file`, and `.cu__delete = ctf__cu_delete`.
- Constructors parse CTF payloads into internal tags: `create_new_base_type`, `create_new_base_type_float`, `create_new_array`, `create_new_subroutine_type`, `create_new_class`, `create_new_union`, `create_new_enumeration`, `create_new_forward_decl`, `create_new_typedef`, and `create_new_tag`.
- `function__new` reads CTF function records while pairing them with ELF symbols.
- `variable__new` creates global variables from object records and ELF symbols.
- `class__fixup_ctf_bitfields` repairs byte offsets, sizes, and bitfield metadata after raw member offsets are loaded.

## Control Flow
`ctf__load_file` creates a CTF state and CU, wires them through `priv`, calls `ctf__load`, then `ctf__load_sections`. Section loading first loads the CTF symtab, then functions, then types, then objects. Type loading walks the CTF type section from `ctf_type_off` to `ctf_str_off`, decodes the info word, handles short versus full type records, dispatches by CTF kind, advances by the payload size returned by each constructor, and assigns numeric type IDs. After loading, bitfields are fixed, the CU is either passed to `conf->steal` or added to `cus`.

## Dependencies
The loader depends on `libctf.h`, `ctf.h`, `dutil.h`, `dwarves.h`, zlib, GElf/libelf, and POSIX/standard C headers. It relies on `ctf__get16`, `ctf__get32`, string-table helpers, and CTF symtab iterators to handle endian/layout details.

## Integration Points
The debug-format ops object lets generic `cus__load_file` select the CTF loader. Its output model is consumed by pahole printers, `codiff`, `ctracer`, and diff scripts. It is the consumer-side counterpart to `ctf_encoder.c` and is exercised by `ctfdwdiff`.

## Risks
- Multidimensional arrays are flattened to a single dimension.
- Function records are read in symbol-table order, so CTF function-section alignment with filtered symtab functions is critical.
- Unknown CTF kinds return `-EINVAL`; unknown CTF type 0 entries are nullified and warned.
- Bitfield fixup depends on recognizing base type names and enum sizing; unknown base names can result in zero sizes in output.
- Some errors leak partially allocated CTF/CU state because early returns do not always funnel through common cleanup.

## Test/Build Signals
Build requires CTF helper support, zlib, and libelf/GElf. Runtime validation includes successful `ctf__load`, `ctf__load_symtab`, function/type/object section loading, and correct `cu__fixup_ctf_bitfields`. `ctfdwdiff` provides an end-to-end signal by comparing CTF and DWARF interpretations.
