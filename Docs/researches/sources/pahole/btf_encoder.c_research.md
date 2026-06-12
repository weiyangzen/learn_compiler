# Research: sources/pahole/btf_encoder.c

## Purpose
`btf_encoder.c` converts pahole's internal DWARF-derived compilation-unit model into BTF records using libbpf, then writes the result either as raw BTF or as `.BTF` and optional `.BTF.base` ELF sections. It also encodes selected functions, global/per-CPU variables, declaration/type tags, kfunc metadata, and distilled-base BTF when requested by `conf_load`.

## Important APIs/Data Structures
- Public entry points: `btf_encoder__new`, `btf_encoder__delete`, `btf_encoder__encode_cu`, and `btf_encoder__encode`.
- `struct btf_encoder` owns the libbpf `struct btf`, current `struct cu`, source/output filenames, ELF symtab, BTF type-id offset, section metadata, variable-encoding flags, saved function states, and cached per-ELF function tables.
- `struct btf_encoder_func_state` stores a deferred function signature: ELF function, exact symbol, return/parameter type IDs, parameter names, annotation records, address, and reliability flags such as optimized, unexpected register, inconsistent prototype, reordered parameter, and ambiguous address.
- `struct elf_function` and `struct elf_functions` normalize ELF `STT_FUNC` symbols by unsuffixed function name while retaining all symbol aliases/addresses for canonical signature selection.
- `struct elf_secinfo` records ELF section address, size, type, inclusion policy, and buffered `btf_var_secinfo` entries.
- Encoding helpers wrap libbpf calls: `btf_encoder__add_base_type`, `btf_encoder__add_struct_type`, `btf_encoder__add_enum_type`, `btf_encoder__add_ref_type`, `btf_encoder__add_array`, `btf_encoder__add_var`, `btf_encoder__add_datasec`, `btf_encoder__add_decl_tag`, and function-prototype helpers.

## Control Flow
`btf_encoder__new` allocates the encoder, creates a split BTF object, copies feature flags from `conf_load`, builds/caches an ELF function table, derives endianness from the CU ELF header, indexes sections, marks sections eligible for global/per-CPU variables, and optionally scans `.BTF_ids` to mark kfuncs. `btf_encoder__encode_cu` sets `type_id_off`, ensures an array index type, walks all CU types through `btf_encoder__encode_tag`, checks ID drift, emits namespace annotations as declaration tags, saves eligible function signatures, and encodes eligible variables. `btf_encoder__encode` flushes saved functions after sorting/combining duplicate states, emits datasec records for sections with variables, deduplicates BTF, then writes raw output or updates ELF sections.

Function emission is deliberately deferred: `btf_encoder__save_func` captures a CU function's prototype and annotations, then `btf_encoder__add_saved_funcs` groups matching ELF functions, shares reliability flags across duplicates, optionally emits exact true-signature symbols, skips unreliable prototypes, and emits BTF `FUNC_PROTO`/`FUNC` records. Kfuncs can be tagged with `bpf_kfunc`, `bpf_fastcall`, and address-space type attributes derived from BTF ID set flags. Variable emission filters to top-level global-storage variables in included ELF sections, validates BTF names, resolves spec declarations, computes section-relative offsets, emits `VAR`, emits annotation decl tags, and buffers datasec entries for final section emission.

## Dependencies
The file depends on libbpf BTF APIs from `<bpf/btf.h>` and `<bpf/libbpf.h>`, Linux BTF constants from `<linux/btf.h>`, libelf/GElf through included project headers, project models from `dwarves.h`, symbol helpers from `elf_symtab.h`, the public declarations in `btf_encoder.h`, and buffered storage from `gobuffer.h`. It uses POSIX file APIs, `qsort`/`bsearch`, `<search.h>` tree functions indirectly for included helpers, and `llvm-objcopy` via `system()` when adding a missing ELF BTF section.

## Integration Points
The encoder is instantiated by higher-level pahole loading/encoding code through `btf_encoder.h`. It consumes `struct cu`, `struct function`, `struct variable`, `struct tag`, annotations, and `struct conf_load` flags produced by the debug-info loaders. It shares utility helpers such as `zalloc`, `zfree`, `strstarts`, and `elf_section_by_idx` with `dutil.c`. It writes to ELF objects and relies on the source CU's `Elf *` and symbol table for function/variable correlation. Its BTF output is the counterpart to `btf_loader.c`, and `btfdiff` exercises the round-trip by comparing DWARF-derived and BTF-derived pahole output.

## Risks
- BTF type ID stability is critical; skipped types and offset calculations can trigger ID drift and abort encoding.
- The `types__match` function's `BTF_KIND_FUNC_PROTO` parameter loop compares `t1->type`/`t2->type` instead of each parameter's type, which is a suspicious correctness risk for prototype matching.
- `btf_encoder__save_func` frees a pointer into `encoder->func_states.array` on error (`free(state)`), which is unsafe because the state is not separately allocated.
- ELF modification falls back to shelling out to `llvm-objcopy` through a formatted command string; unusual filenames or environment values can make this brittle.
- Kfunc parsing assumes `.BTF_ids` layout, symbol naming conventions, and libbpf feature availability; older libbpf versions return `-ENOTSUP` for enum64, type attributes, or distilled base.
- Variable encoding is sensitive to DWARF location quality, ELF section boundaries, zero addresses, name validity, and type-size availability.

## Test/Build Signals
Build signals include successful compilation against libbpf/libelf headers with feature probes for optional libbpf APIs. Runtime signals are verbose BTF type/member/function logs, `btf__dedup` success, raw file writes matching `btf__raw_data` size, successful ELF update or `llvm-objcopy --add-section`, and successful `btfdiff` comparison against DWARF output. Focused tests should cover enum64 gating, invalid variable/function names with and without force mode, kfunc tags, per-CPU/global datasecs, raw and ELF output, true-signature handling for suffixed functions, and skip paths for uncertain function prototypes.
