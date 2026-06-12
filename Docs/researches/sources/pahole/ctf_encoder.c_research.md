# Research: sources/pahole/ctf_encoder.c

## Purpose
`ctf_encoder.c` converts a single pahole `struct cu` into CTF data using `libctf` helpers. It emits type records, function records ordered by symbol table, object records for global variables, compresses/encodes the CTF blob, and attaches it to the CU's ELF-backed CTF state.

## Important APIs/Data Structures
- Public API: `cu__encode_ctf(struct cu *cu, int verbose)`.
- Type-specific encoders: `base_type__encode`, `pointer_type__encode`, `typedef__encode`, `fwd_decl__encode`, `structure_type__encode`, `array_type__encode`, `subroutine_type__encode`, and `enumeration_type__encode`.
- `dwarf_to_ctf_type` maps DWARF tag constants to CTF kind constants.
- `tag__check_id_drift` enforces that CTF IDs match CU core IDs.
- Hash helpers `hashaddr__find_function` and `hashaddr__find_variable` use address buckets to match ELF symbols back to loaded functions/variables.

## Control Flow
`cu__encode_ctf` creates a CTF context for the CU's filename/ELF, caches the CU symbol table, attaches global strings, then walks all CU types and dispatches `tag__encode_ctf`. It builds an address hash of functions and iterates cached symtab functions, emitting placeholder function records when no debug-info function matches. It repeats the pattern for global variables and symtab objects. Finally it calls `ctf__encode(ctf, CTF_FLAGS_COMPR)`, deletes the CTF context, and returns success or an error after printing the failing symbol.

## Dependencies
The file depends on `dwarves.h`, `libctf.h`, `ctf.h`, `hash.h`, `elf_symtab.h`, and `<inttypes.h>`. It references an external `struct strings *strings` supplied elsewhere by the DWARF loader path.

## Integration Points
The public function is declared in `ctf_encoder.h` and is used by pahole paths that request CTF output. It consumes the same internal CU model populated by DWARF loaders or other debug formats. Its output is intended to be readable by `ctf_loader.c` and comparable through `ctfdwdiff`.

## Risks
- The encoder relies on CTF ID allocation matching CU type IDs exactly; skipped or reordered types trigger ID drift.
- Function and object records are aligned to symtab iteration order, so symbol filtering in `ctf__ignore_symtab_function/object` must remain consistent with loader expectations.
- Missing function/variable debug info emits zero-type placeholders, preserving count but losing detail.
- The external `strings` handoff is called out as a FIXME and couples this encoder to DWARF-loader global state.
- Array dimensions are flattened by multiplying all dimensions.

## Test/Build Signals
Build requires `libctf` helpers and ELF symtab support. Runtime signals include successful `ctf__new`, `cu__cache_symtab`, no ID drift messages, successful `ctf__add_*` calls for functions/objects, and a successful `ctf__encode`. `ctfdwdiff` is an integration signal for comparing CTF-loaded and DWARF-loaded tool output.
