# Research: sources/pahole/dutil.h

## Purpose
`dutil.h` declares shared utilities and inline helpers for pahole tools: bit operations, rounding/log macros, argp metadata macros, string-list data structures, ELF section helpers, nullable freeing, string prefix checks, and compatibility definitions.

## Important APIs/Data Structures
- Bit helpers: `is_power_of_2`, `fls`, `fls64`, `__fls`, `fls_long`, `__roundup_pow_of_two`, `__ilog2_u32`, `__ilog2_u64`, `ilog2`, and `roundup_pow_of_two`.
- Utility macros: `roundup`, `__maybe_unused`, `__pure`, `ARGP_PROGRAM_VERSION_HOOK_DEF`, `ARGP_PROGRAM_BUG_ADDRESS_DEF`, and fallback constants such as `DW_TAG_LLVM_annotation` and `BTF_KIND_ENUM64`.
- `struct str_node` and `struct strlist` define rb-tree/list-backed string sets.
- Declared functions include `strlist__new/delete/add/load/remove/has_entry`, `zalloc`, `__zfree`, `elf_section_by_name`, `elf_section_by_idx`, and `strlwr`.
- Inline helpers: `strlist__empty`, `strstarts`, and a fallback `elf_getshdrstrndx` wrapper for older elfutils.

## Control Flow
Most logic is inline or macro-expanded. `fls`/`fls64` compute the index of the most significant set bit with compiler builtins or manual shifts depending on word size. `ilog2` selects a constant-folded path for compile-time constants and a helper path otherwise. `strstarts` compares a prefix-length slice. The exported functions are implemented in `dutil.c`.

## Dependencies
The header depends on standard and system headers including `<stdbool.h>`, `<linux/stddef.h>`, `<stddef.h>`, `<string.h>`, `<elf.h>`, `<gelf.h>`, and `<asm/bitsperlong.h>`, plus local `rbtree.h` and `list.h`.

## Integration Points
This header is included by many tools and loaders in this subset, including BTF/CTF loaders, `codiff.c`, `ctracer.c`, and `dtagnames.c`. Its argp macros are used by argp-based tools to define version hooks. Its compatibility definitions allow code to build across older DWARF/BTF/libelf headers.

## Risks
The bit macros have undefined or sentinel behavior for invalid inputs such as `roundup_pow_of_two(0)` and `ilog2(0)`. The header relies on Linux-specific headers (`asm/bitsperlong.h`, `linux/stddef.h`), limiting portability. `strstarts` assumes non-NULL strings. The fallback `elf_getshdrstrndx` is conditional on `SHT_GNU_ATTRIBUTES`, which is a proxy for old elfutils rather than a direct feature test.

## Test/Build Signals
Build signals include successful compilation on both 32-bit and 64-bit `BITS_PER_LONG` configurations and with older/newer libelf/BTF headers. Unit tests should verify bit helper edge cases, string-list API behavior through `dutil.c`, and `strstarts` prefix matching.
