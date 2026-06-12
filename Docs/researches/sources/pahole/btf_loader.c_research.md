# Research: sources/pahole/btf_loader.c

## Purpose
`btf_loader.c` loads BTF from an object file into pahole's internal `cus`/`cu` model. It maps libbpf BTF types to DWARF-like tags, reconstructs functions, variables, structs, unions, enums, arrays, typedefs, qualifiers, BTF type/decl tags, and then fixes layout metadata such as bitfield offsets and inferred alignment.

## Important APIs/Data Structures
- Public integration is via `struct debug_fmt_ops btf__ops`, whose `.load_file` is `cus__load_btf` and `.cu__delete` is `btf__cu_delete`.
- `cus__load_btf` creates one `struct cu`, parses BTF with `btf__parse_split`, stores the `struct btf *` in `cu->priv`, sets endianness and pointer size, loads sections/types, performs bitfield fixups, and adds or steals the CU.
- Type constructors include `create_new_int_type`, `create_new_float_type`, `create_new_array`, `create_new_class`, `create_new_union`, `create_new_enumeration`, `create_new_enumeration64`, `create_new_subroutine_type`, `create_new_forward_decl`, `create_new_typedef`, `create_new_variable`, and `create_new_tag`.
- `process_decl_tag` attaches BTF declaration tag strings to the target tag's `attributes` list.
- `class__fixup_btf_bitfields` and `class__infer_alignment` derive byte sizes, bitfield positions, and alignment from BTF offsets and the resolved member types.

## Control Flow
Loading starts in `cus__load_btf`: allocate a CU, set BTF-specific CU metadata, parse the file with optional base BTF from `conf_load`, then call `btf__load_sections`. `btf__load_sections` delegates to `btf__load_types`, which iterates BTF IDs from 1 to `btf__type_cnt() - 1`, dispatches by `btf_kind`, and adds matching internal tags at the same numeric IDs. A second pass handles `BTF_KIND_DECL_TAG` after targets are available. After all tags are created, `cu__fixup_btf_bitfields` walks structs/unions and fills in member byte size, bit size, bitfield offset, and inferred alignment.

## Dependencies
The loader depends on libbpf BTF parsing and accessors, Linux BTF constants, zlib, GElf/libelf types, `dutil.h` helpers, and the core pahole model in `dwarves.h`. Optional enum64 support is gated by `LIBBPF_MAJOR_VERSION >= 1`.

## Integration Points
The `btf__ops` object registers BTF as a debug format with the generic `cus__load_file` machinery. Loaded CUs use `btf__cu_delete` to free `cu->priv`. The output model is consumed by tools such as pahole printing paths, `btfdiff`, `codiff`, and any other code that iterates `struct cu` tags/functions/variables.

## Risks
- Arrays are reconstructed as one flattened dimension, losing original multidimensional structure.
- `BTF_KIND_DATASEC` is intentionally ignored, so runtime variable placement is not reconstructed into the internal model.
- Decl tags attach attributes by referenced BTF ID; malformed or out-of-order references are warned and skipped.
- Bitfield/alignment inference is heuristic and can differ from source layout, especially for zero-size fields, packed structs, or unresolved member types.
- Enum64 is unavailable on older libbpf major versions and returns `-ENOTSUP`.

## Test/Build Signals
Build signals require libbpf, Linux BTF headers, zlib, and libelf/GElf. Runtime signals include successful `btf__parse_split`, nonzero pointer size from `btf__pointer_size`, no negative constructor errors during `btf__load_types`, successful bitfield fixup, and successful `cus__add` or `conf->steal` handoff. `btfdiff` is a practical integration test because it compares pahole output loaded from BTF against DWARF output.
